# Overview over the implementation deatils for API v0.0.2
| | Version |
| --- | ---|
| R-Client | 0.2.x |
| API | 0.0.2 |

| Backend Endpoint                                            | R Client Function | Wrapper Function   |
|-------------------------------------------------------------|-------------------|--------------------|
| [GET] /capabilities                                         | capabilities      | capabilities       |
| [GET] /capabilities/output_formats                          | formats           | formats            |
| [GET] /capabilities/services                                | services          | services           |
| [GET] /data                                                 | listData          | listCollection     |
| [GET] /data/opensearch                                      |                   |                    |
| [GET] /data/{product_id}                                    | describeProduct   | describeCollection |
| [GET] /processes                                            | listProcesses     | listPorcesses      |
| [GET] /processes/opensearch                                 |                   |                    |
| [GET] /processes/{process_id}                               | describeProcess   | describeProcess    |
| [GET] /udf_runtimes                                         | udf_runtimes      | udfRuntimes        |
| [GET] /udf/{lang}/{udf_type}                                | describeUdfType   | describeUdfType    |
| [GET] /users/{user_id}/process_graphs                       | listGraphs        | listGraphs         |
| [POST] /users/{user_id}/process_graphs                      | storeGraph        | storeGraph         |
| [GET] /users/{user_id}/process_graphs/{process_graph_id}    | describeGraph     | describeGraph      |
| [PUT] /users/{user_id}/process_graphs/{process_graph_id}    | replaceGraph      | replaceGraph       |
| [DELETE] /users/{user_id}/process_graphs/{process_graph_id} | deleteGraph       | deleteGraph        |
| [GET] /users/{user_id}/files                                | listUserFiles     | listFiles          |
| [GET] /users/{user_id}/files/{path}                         | downloadUserFile  | downloadUserData   |
| [PUT] /users/{user_id}/files/{path}                         | uploadUserFile    | uploadUserData     |
| [DELETE] /users/{user_id}/files/{path}                      | deleteUserFile    | deleteUserData     |
| [GET] /users/{user_id}/jobs                                 | listJobs          | listJobs           |
| [GET] /users/{user_id}/services                             | listServices      | listServices       |
| [GET] /users/{user_id}/credits                              | getUserCredits    | credits            |
| [GET] /auth/login                                           | login             | connect            |
| [POST] /auth/register                                       |                   |                    |
| [POST] /execute                                             | execute           | executeTask        |
| [POST] /services                                            | createService     | defineService      |
| [POST] /jobs                                                | storeJob          | defineJob          |
| [PATCH] /jobs/{job_id}                                      | modifyJob         | modifyJob          |
| [GET] /jobs/{jobs_id}                                       | describeJob       | describeJob        |
| [GET] /jobs/{job_id}/subscribe                              |                   | followJob          |
| [PATCH] /jobs/{job_id}/queue                                | queue             | queueJob           |
| [PATCH] /jobs/{job_id}/pause                                | pause             | pauseJob           |
| [PATCH] /jobs/{job_id}/cancel                               | cancel            | cancelJob          |
| [GET] /jobs/{jobs_id}/download                              | results           | downloadJob        |
| [PATCH] /services/{service_id}                              | modifyService     | modifyService      |
| [GET] /services/{service_id}                                | describeService   | describeService    |
| [DELETE] /services/{service_id}                             | deleteService     | deleteService      |

There are also some utility functions that encapsulate multiple calls like `orderResult` and `defineUdf`