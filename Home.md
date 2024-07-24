# Wiki - Network Topology/App Behavior

Please see the graph below for a basic graphical depiction of the entire service app:

```mermaid
graph LR;
    A[Client HTTP Request]--http:post:send-->B[trigger-etl-data upload-service]
    B--http:put:receive-->C[load-data-file-service]--load_to_db_worker.py-->D[sql-server-service]
    C--response:200:OK-->B
    B--response::200:OK-->A;
```