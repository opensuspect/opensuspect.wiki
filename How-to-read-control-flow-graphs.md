Each graph can contain three big boxes: client 1, server and client 2. Client 1 is the client where a certain action is done, and client 2 is the client which gets the information about the event from the server.

Each big box can contain multiple boxes that represent different source code files.

The source code file boxes contain small tables with the functions. Every table has the function name at the top most cell. What the function does follows from top to bottom. If a control element is found (conditional, loop), the description of the condition / loop is shown on the left, and the execution inside the conditional or loop block is on the right, with the successive commands following top to bottom. In case of multiple levels of nesting, the table is gaining more and more columns.

Arrows represent function calls. Returns are not explicitly shown in the control flow graphs. Whenever the function returns, it should be assumed that the next cell of the calling function follows.

Legend:
 * Black arrow = local function call
 * Blue arrow = remote call to server
 * Green arrow = remote call from server to a single client
 * Red arrow = remote call from server to all clients