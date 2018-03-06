# Implementation overview for API v0.0.2

| | Version |
| --- | ---|
| R-Client | 0.2.x |
| API | 0.0.2 |

| Backend Endpoint                                            | R Client Function | Wrapper Function   | supported |
|-------------------------------------------------------------|-------------------|--------------------|:---------:|
| [GET] /capabilities                                         | capabilities      | listCapabilities       | <li>- [x] </li> |
| [GET] /capabilities/output_formats                          | formats           | listFormats            | <li>- [x] </li> |
| [GET] /capabilities/services                                | services          | services           | <li>- [x] </li> |
| [GET] /data                                                 | listData          | listCollection     | <li>- [x] </li> |
| [GET] /data/opensearch                                      |                   |                    | <li>- [ ] </li> |
| [GET] /data/{product_id}                                    | describeProduct   | describeCollection | <li>- [x] </li> |
| [GET] /processes                                            | listProcesses     | listProcesses      | <li>- [x] </li> |
| [GET] /processes/opensearch                                 |                   |                    | <li>- [ ] </li> |
| [GET] /processes/{process_id}                               | describeProcess   | describeProcess    | <li>- [x] </li> |
| [GET] /udf_runtimes                                         | udf_runtimes      | udfRuntimes        | <li>- [x] </li> |
| [GET] /udf/{lang}/{udf_type}                                | describeUdfType   | describeUdfType    | <li>- [x] </li> ||
| [GET] /users/{user_id}/process_graphs                       | listGraphs        | listGraphs         | <li>- [x] </li> |
| [POST] /users/{user_id}/process_graphs                      | storeGraph        | storeGraph         | <li>- [x] </li> |
| [GET] /users/{user_id}/process_graphs/{process_graph_id}    | describeGraph     | describeGraph      | <li>- [x] </li> |
| [PUT] /users/{user_id}/process_graphs/{process_graph_id}    | replaceGraph      | replaceGraph       | <li>- [x] </li> |
| [DELETE] /users/{user_id}/process_graphs/{process_graph_id} | deleteGraph       | deleteGraph        | <li>- [x] </li> |
| [GET] /users/{user_id}/files                                | listUserFiles     | listFiles          | <li>- [x] </li> |
| [GET] /users/{user_id}/files/{path}                         | downloadUserFile  | downloadUserData   | <li>- [x] </li> |
| [PUT] /users/{user_id}/files/{path}                         | uploadUserFile    | uploadUserData     | <li>- [x] </li> |
| [DELETE] /users/{user_id}/files/{path}                      | deleteUserFile    | deleteUserData     | <li>- [x] </li> |
| [GET] /users/{user_id}/jobs                                 | listJobs          | listJobs           | <li>- [x] </li> |
| [GET] /users/{user_id}/services                             | listServices      | listServices       | <li>- [x] </li> |
| [GET] /users/{user_id}/credits                              | getUserCredits    | credits            | <li>- [x] </li> |
| [GET] /auth/login                                           | login             | connect            | <li>- [x] </li> |
| [POST] /auth/register                                       |                   |                    | <li>- [ ] </li> |
| [POST] /execute                                             | execute           | executeTask        | <li>- [x] </li> |
| [POST] /services                                            | createService     | defineService      | <li>- [x] </li> |
| [POST] /jobs                                                | storeJob          | defineJob          | <li>- [x] </li> |
| [PATCH] /jobs/{job_id}                                      | modifyJob         | modifyJob          | <li>- [x] </li> |
| [GET] /jobs/{jobs_id}                                       | describeJob       | describeJob        | <li>- [x] </li> |
| [GET] /jobs/{job_id}/subscribe                              |                   | followJob          | <li>- [ ] </li> |
| [PATCH] /jobs/{job_id}/queue                                | queue             | queueJob           | <li>- [x] </li> |
| [PATCH] /jobs/{job_id}/pause                                | pause             | pauseJob           | <li>- [x] </li> |
| [PATCH] /jobs/{job_id}/cancel                               | cancel            | cancelJob          | <li>- [x] </li> |
| [GET] /jobs/{jobs_id}/download                              | results           | downloadJob        | <li>- [x] </li> |
| [PATCH] /services/{service_id}                              | modifyService     | modifyService      | <li>- [ ] </li> |
| [GET] /services/{service_id}                                | describeService   | describeService    | <li>- [x] </li> |
| [DELETE] /services/{service_id}                             | deleteService     | deleteService      | <li>- [x] </li> |

There are also some utility functions that encapsulate multiple calls like `orderResult` and `defineUdf`