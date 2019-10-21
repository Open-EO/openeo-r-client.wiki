# Implementation overview v0.5.x

| | Version |
| --- | ---|
| R-Client | 0.5.x |
| API | 0.4.0 / 0.4.1 / 0.4.2 |

| Backend Endpoint                                            | Wrapper Function   | supported |
|-------------------------------------------------------------|--------------------|:---------:|
| [GET] / | capabilities | <li>- [x] </li> |
| [GET] /output_formats | list_file_types |<li>- [x] </li> |
| [GET] /service_types | list_service_types |<li>- [x] </li> |
| [GET] /udf_runtimes | list_udf_runtimes |<li>- [x] </li> |
| [GET] /collections | list_collections |<li>- [x] </li> |
| [GET] /collections/{collection_id} | describe_collection |<li>- [x] </li> |
| [GET] /processes | list_processes |<li>- [x] </li> |
| [GET] /process_graphs | list_process_graphs |<li>- [x] </li> |
| [POST] /process_graphs | create_process_graph |<li>- [x] </li> |
| [GET] /process_graphs/{process_graph_id} | describe_process_graph |<li>- [x] </li> |
| [PATCH] /process_graphs/{process_graph_id} | update_process_graph |<li>- [x] </li> |
| [DELETE] /process_graphs/{process_graph_id} | delete_process_graph |<li>- [x] </li> |
| [GET] /files/{user_id} | list_files |<li>- [x] </li> |
| [GET] /files/{user_id}/{path} | download_file |<li>- [x] </li> |
| [PUT] /files/{user_id}/{path} | upload_file |<li>- [x] </li> |
| [DELETE] /files/{user_id}/{path} | delete_file |<li>- [x] </li> |
| [GET] /credentials/basic | login |<li>- [x] </li> |
| [GET] /credentials/oidc | login |<li>- [x] </li> |
| [POST] /result | compute_result |<li>- [x] </li> |
| [GET] /jobs | list_jobs |<li>- [x] </li> |
| [POST] /jobs | create_job |<li>- [x] </li> |
| [PATCH] /jobs/{job_id} | update_job |<li>- [x] </li> |
| [GET] /jobs/{job_id} | describe_job |<li>- [x] </li> |
| [DELETE] /jobs/{job_id} | delete_job |<li>- [x] </li> |
| [GET] /jobs/{job_id}/estimate | estimate_job |<li>- [x] </li> |
| [POST] /jobs/{job_id}/results | start_job |<li>- [x] </li> |
| [DELETE] /jobs/{job_id}/results | stop_job |<li>- [x] </li> |
| [GET] /jobs/{job_id}/results | list_results |<li>- [x] </li> |
| [GET] /subscription | follow_job |<li>- [ ] </li> |
| [GET] /services | list_services |<li>- [x] </li> |
| [POST] /services | create_service |<li>- [x] </li> |
| [GET] /services/{service_id} | describe_service |<li>- [x] </li> |
| [PATCH] /services/{service_id} | update_service |<li>- [x] </li> |
| [DELETE] /services/{service_id} | delete_service |<li>- [x] </li> |
| [GET] /me | describe_account |<li>- [x] </li> |
| [POST] /validation | validate_process_graph |<li>- [x] </li> |



# Implementation overview v0.4.1

| | Version |
| --- | ---|
| R-Client | 0.4.1 |
| API | 0.4.0 / 0.4.1 / 0.4.2 |

| Backend Endpoint                                            | Wrapper Function   | supported |
|-------------------------------------------------------------|--------------------|:---------:|
| [GET] / | capabilities | <li>- [x] </li> |
| [GET] /output_formats | list_file_types |<li>- [x] </li> |
| [GET] /service_types | list_service_types |<li>- [x] </li> |
| [GET] /udf_runtimes | list_udf_runtimes |<li>- [x] </li> |
| [GET] /collections | list_collections |<li>- [x] </li> |
| [GET] /collections/{collection_id} | describe_collection |<li>- [x] </li> |
| [GET] /processes | list_processes |<li>- [x] </li> |
| [GET] /process_graphs | list_process_graphs |<li>- [x] </li> |
| [POST] /process_graphs | create_process_graph |<li>- [x] </li> |
| [GET] /process_graphs/{process_graph_id} | describe_process_graph |<li>- [x] </li> |
| [PATCH] /process_graphs/{process_graph_id} | update_process_graph |<li>- [x] </li> |
| [DELETE] /process_graphs/{process_graph_id} | delete_process_graph |<li>- [x] </li> |
| [GET] /files/{user_id} | list_files |<li>- [x] </li> |
| [GET] /files/{user_id}/{path} | download_file |<li>- [x] </li> |
| [PUT] /files/{user_id}/{path} | upload_file |<li>- [x] </li> |
| [DELETE] /files/{user_id}/{path} | delete_file |<li>- [x] </li> |
| [GET] /credentials/basic | login |<li>- [x] </li> |
| [GET] /credentials/oidc | login |<li>- [x] </li> |
| [POST] /result | compute_result |<li>- [x] </li> |
| [GET] /jobs | list_jobs |<li>- [x] </li> |
| [POST] /jobs | create_job |<li>- [x] </li> |
| [PATCH] /jobs/{job_id} | update_job |<li>- [x] </li> |
| [GET] /jobs/{job_id} | describe_job |<li>- [x] </li> |
| [DELETE] /jobs/{job_id} | delete_job |<li>- [x] </li> |
| [GET] /jobs/{job_id}/estimate | estimate_job |<li>- [x] </li> |
| [POST] /jobs/{job_id}/results | start_job |<li>- [x] </li> |
| [DELETE] /jobs/{job_id}/results | stop_job |<li>- [x] </li> |
| [GET] /jobs/{job_id}/results | list_results |<li>- [x] </li> |
| [GET] /subscription | follow_job |<li>- [ ] </li> |
| [GET] /services | list_services |<li>- [x] </li> |
| [POST] /services | create_service |<li>- [x] </li> |
| [GET] /services/{service_id} | describe_service |<li>- [x] </li> |
| [PATCH] /services/{service_id} | update_service |<li>- [x] </li> |
| [DELETE] /services/{service_id} | delete_service |<li>- [x] </li> |
| [GET] /me | describe_account |<li>- [x] </li> |
| [POST] /validation | validate_process_graph |<li>- [x] </li> |

# Implementation overview v0.0.2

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