# n8n-nodes-parsewise

An independent n8n community node, not affiliated with Parsewise. It extracts structured data from documents and provides access to projects, results, dimensions, and webhooks.

## Installation

Install `n8n-nodes-parsewise` in n8n under **Settings > Community nodes**.

## Credentials and setup

1. In Parsewise, create an API key under **Developer > API Keys**.
2. In n8n, create a **Parsewise API** credential, enter the key in **API Key**, and save it. Select this credential in each Parsewise node.
3. The credential test sends an authenticated `GET` request to `https://api.parsewise.ai/api/v1/projects/`. The key is sent in the `X-API-Key` header. The node uses `https://api.parsewise.ai/api/v1` as its fixed base URL; it is not configurable in the credential.

See the [Parsewise API documentation](https://docs.parsewise.ai/api) for authentication and request details.

## Resources and operations

### Document

Submit documents for structured extraction.

- **Extract**: Upload one or more documents with a JSON Schema and an Auto Map choice.

### Project

Check the processing state of a project.

- **Get Status**: Get the status for a Project ID.

### Result

Retrieve extraction results for a project.

- **List**: Get one page of results for a Project ID using Page and Page Size.
- **Get**: Get a result using its Project ID and Result ID.

### Dimension

Create a dimension in a project.

- **Create**: Create a dimension with a Project ID and Dimension Name, and an optional Description.

### Webhook

Manage webhook registrations.

- **List**: List webhooks.
- **Create**: Register a Webhook URL and comma-separated Events, with an optional Webhook Name and Custom Headers JSON.

## Example: extract an invoice

This example uses an incoming binary file and reads the results after processing. For a URL instead, leave Binary Properties empty and enter the document URL in Document URLs.

1. Add a node that supplies a document as an n8n binary property named `data`. Add a Parsewise node named **Extract invoice**, select your credential, and set:
   - **Resource**: Document
   - **Operation**: Extract
   - **Binary Properties**: `data`
   - **Document URLs**: empty
   - **Auto Map**: on
   - **Project Name**: `Invoice example` (optional)
   - **JSON Schema**:

   ```json
   {
     "type": "object",
     "properties": {
       "invoice_number": { "type": "string" },
       "total_due": { "type": "string" },
       "due_date": { "type": "string" }
     }
   }
   ```

   Extract is asynchronous: it returns the project ID right away and processing continues in Parsewise. Example response:

   ```json
   { "project_id": "3f6c1a2e-..." }
   ```

2. Add a **Wait** node after Extract invoice, for example one minute, then a Parsewise node named **Check status**:
   - **Resource**: Project
   - **Operation**: Get Status
   - **Project ID**: `{{ $('Extract invoice').item.json.project_id }}`

   If Get Status is connected directly to Extract, `{{ $json.project_id }}` also references the returned ID. Use the named-node expression above in the loop so the ID remains available after the status response replaces the current item.

   Abridged example status response (the fields the next step checks):

   ```json
   { "pipeline_running": false, "schema_status": "success" }
   ```

3. Add an **IF** node after Check status. Continue to results only when `{{ $json.pipeline_running }}` is `false` **and** `{{ $json.schema_status }}` is `success`. If `schema_status` is `failed`, route to an error path instead of polling forever. Otherwise loop back to Wait and check again. Add a retry limit or timeout appropriate for your workflow.

4. On the success path, add a Parsewise node:
   - **Resource**: Result
   - **Operation**: List
   - **Project ID**: `{{ $('Extract invoice').item.json.project_id }}`
   - **Page**: `1`
   - **Page Size**: `10`

   Example response:

   ```json
   {
     "results": [
       {
         "agent_name": "Invoice Number",
         "resolution_result": {
           "id": "r",
           "value": "INV-1042",
           "resolution_status": "Resolved"
         }
       }
     ],
     "count": 1,
     "page": 1,
     "page_size": 10
   }
   ```

   List retrieves one page per request; increment Page to request another page. The included workflow shows how to find result values by `agent_name`.

## Input and error notes

- **Binary Properties** accepts comma-separated names of binary properties on the incoming item. Its default is `data`. Clear it if using only URLs, or the node will also try to read a binary named `data`.
- **Document URLs** accepts comma- or newline-separated URLs. The node downloads each URL and uploads the downloaded content as a file. Binary files and URLs can be combined. At least one binary property or URL is required.
- Extract parses JSON Schema as JSON before sending it. The node sends `schema`, `auto_map`, an optional `project_name`, and the files as multipart form data. Invalid JSON, missing binary data, failed downloads, and API errors cause an error; with n8n's Continue On Fail enabled, the item contains an `error` message instead.
- Page and Page Size have a minimum of 1 in the node. No maximum or automatic pagination is defined in the node.
- With Auto Map on, live testing found that uploading several near-identical documents in one call can produce duplicate agent names and a failed schema mapping. Extract one document per project when in doubt.
- Webhook delivery uses custom shared headers according to the documentation. This package does not provide a trigger because signature verification is not documented.

## Compatibility

The package does not specify a minimum n8n version in `package.json`. It requires Node.js 20 or later.

## Workflow template

[`examples/template-parsewise-invoice-extraction.json`](examples/template-parsewise-invoice-extraction.json): **Extract invoice fields from Gmail with Parsewise, Google Sheets and Slack**. Import it in n8n (Workflows > Import from file). Setup steps are in the yellow sticky note.

## Resources

- [Parsewise API documentation](https://docs.parsewise.ai/api)
- [Report an issue](https://github.com/khmuhtadin/n8n-nodes-parsewise/issues)
- [n8n community nodes documentation](https://docs.n8n.io/integrations/community-nodes/)

## About the author

Khairul Muhtadin, n8n Ambassador (https://www.linkedin.com/in/khmuhtadin).

## License

MIT. See the package's license information.
