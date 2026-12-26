ELK Stack - Centralized Log Monitoring Project



NCCS Cybersecurity Internship | Task 01: Explore the ELK Stack



1\. Project Overview



This project demonstrates the deployment and configuration of the ELK Stack using Docker Compose.



The main objective is to build a centralized log monitoring environment that collects web server access logs, processes them, stores structured log data, and visualizes the results through Kibana.



The project uses synthetic web server access logs for learning and testing purposes.



2\. Technologies Used



| Technology | Version | Purpose |

|---|---|---|

| Elasticsearch | 9.6.0 | Log storage and searching |

| Logstash | 9.6.0 | Log processing |

| Kibana | 9.6.0 | Visualization and monitoring |

| Filebeat | 9.6.0 | Log collection |

| Docker Desktop | 4.102.0 | Container environment |

| Docker Compose | 5.8.1 | Container orchestration |

| Windows | 11 | Host operating system |



3\. Project Architecture



The project follows this workflow:



1\. Filebeat collects sample web server access logs.

2\. Filebeat forwards logs to Logstash.

3\. Logstash processes logs using Grok patterns.

4\. Date filter extracts timestamps.

5\. Mutate filter converts fields into appropriate data types.

6\. Elasticsearch stores processed logs in the `web-logs` index.

7\. Kibana provides searching, dashboards, and alerting.



4\. Project Structure



```text

ELK-Stack-Project/

│

├── dashboards/

├── elasticsearch/

├── filebeat/

│   └── filebeat.yml

├── kibana/

├── logstash/

│   └── pipeline/

│       └── logstash.conf

├── reports/

│   ├── elk-security-retention-resources-licensing.md

│   └── elk-vs-grafana-loki.md

├── sample-logs/

│   └── access.log

├── .env

├── docker-compose.yml

└── README.md

```



5\. Project Features



\- Centralized log collection.

\- Automated log forwarding using Filebeat.

\- Log parsing using Logstash Grok.

\- Timestamp extraction and normalization.

\- Structured log fields.

\- Elasticsearch indexing and searching.

\- Kibana Discover for log investigation.

\- Kibana dashboards for visualization.

\- Kibana alert rule configuration.



6\. Log Processing



Logstash processes incoming web access logs using the following operations:



\- Beats input receives events on port 5044.

\- Grok extracts client IP, HTTP method, request path, HTTP status code, bytes, and response time.

\- Date filter converts the original timestamp.

\- Mutate converts numeric fields into appropriate data types.

\- Elasticsearch output stores processed events in the `web-logs` index.



7\. Dashboard and Monitoring



Kibana is used to explore and visualize the collected web access logs.



The dashboard supports analysis of:



\- Total request volume.

\- HTTP status codes.

\- Error responses.

\- Most frequently accessed endpoints.

\- Request response times.



8\. Alert Configuration



A Kibana alert rule was created to monitor HTTP error conditions.



\*\*Rule name:\*\* Web Server HTTP Error Alert



\*\*Evaluation interval:\*\* 1 minute



\*\*Purpose:\*\* Identify HTTP error conditions for further investigation.



9\. Installation and Execution



Prerequisites



\- Windows 11.

\- Docker Desktop.

\- Docker Compose.

\- Sufficient RAM and disk space.



Step 1: Navigate to the Project



```powershell

cd E:\\ELK-stack-project

```



Step 2: Configure Environment Variables



Create a `.env` file in the project root.



```env

ELASTIC\_PASSWORD=YOUR\_SECURE\_PASSWORD

```



Replace the placeholder with your actual configured password.



Step 3: Start the ELK Stack



```powershell

docker compose up -d

```



Step 4: Verify Running Containers



```powershell

docker ps

```



Step 5: Access Kibana



Open the following address in your browser:



http://localhost:5601



Step 6: Verify Elasticsearch



```powershell

curl.exe -k -u elastic https://localhost:9200

```



Step 7: Check Elasticsearch Indices



```powershell

curl.exe -k -u elastic https://localhost:9200/\_cat/indices?v

```



10\. Security Considerations



\- Elasticsearch authentication is enabled.

\- Credentials are configured through environment variables.

\- HTTPS is used for Elasticsearch communication.

\- Sensitive configuration files should not be published.

\- Production deployments should use trusted certificates and appropriate access controls.



Note: The current lab configuration disables certificate verification in Logstash. This should be corrected before production use.



11\. Data Retention



Elasticsearch Index Lifecycle Management (ILM) can automate index rollover, storage management, and deletion of older logs.



A 30-day retention period is proposed as a recommendation for this project. It is not claimed as an already implemented policy.



12\. Resource Requirements



Configured Docker memory limits:



| Component | Memory limit |

|---|---:|

| Elasticsearch | 3 GB |

| Kibana | 2 GB |

| Logstash | 1 GB |

| Filebeat | 256 MB |

| Total | 6.25 GB |



These are configured limits, not actual measured memory consumption.



13\. ELK Stack vs Grafana Loki



ELK Stack provides full-text and structured log searching through Elasticsearch.



Grafana Loki uses metadata-based indexing and LogQL for querying log data.



ELK was selected for this project because of its structured log processing, detailed searching, investigation, visualization, and alerting capabilities.



Grafana Loki is also a useful alternative for efficient log aggregation, especially in cloud-native environments.



14\. Learning Outcomes



Through this project, I learned:



\- ELK Stack architecture and components.

\- Docker-based deployment.

\- Centralized log collection.

\- Log parsing and transformation.

\- Elasticsearch indexing and querying.

\- Kibana Discover and dashboards.

\- Alert rule configuration.

\- Security and resource considerations.

\- Comparison of centralized logging solutions.



15\. Conclusion



This project demonstrates a centralized log monitoring environment using the ELK Stack.



It provides practical experience with log collection, processing, indexing, searching, visualization, and alerting.



These concepts are valuable for Security Operations Center (SOC) monitoring and security event investigation.



16\. Author



Internship: NCCS Cybersecurity Internship



Project: Task 01 - Explore the ELK Stack



Focus Area: Cybersecurity and Security Operations Center (SOC) Monitoring



