# Week 7 AWS Elastic Beanstalk Deployment Evidence

- **Student Name:** Nikhilesh Maharjan
- **Student ID:** 77576121
- **AWS Region:** `ap-southeast-2` (Sydney)
- **Elastic Beanstalk URL:** `http://week7javacalculator-env.eba-34vitt7q.ap-southeast-2.elasticbeanstalk.com/`
- **Info Endpoint Tested (/api/info):** `http://week7javacalculator-env.eba-34vitt7q.ap-southeast-2.elasticbeanstalk.com/api/info`
- **Cleanup Confirmed (EB Environment Terminated):** Yes. The environment was terminated and the Elastic Beanstalk application was deleted after the live test.

## Reflection & Observations

1. `server.port=${PORT:5000}` uses the `PORT` environment variable when set and otherwise listens on port 5000, which is the default upstream port for Elastic Beanstalk's reverse proxy on this Java platform.
2. The root endpoint returned a JSON health response with `status: ok`, and `/api/info` returned the service and student fields. The Java 21 client called the live endpoint with `a=9` and `b=2`. Add returned 11.0, subtract 7.0, multiply 18.0, and divide 4.5. All four returned HTTP 200. Dividing by zero returned HTTP 400 with `{"error":"Cannot divide by zero"}`.
3. SOAP uses XML envelopes and WSDL can describe the operations and generate strongly typed client code. This REST service uses ordinary HTTP GET requests and compact JSON responses, so the client used Java's built-in `HttpClient`. Postman and curl can also send the requests directly.
4. `mvn clean package` passed in GitHub Actions using Corretto 21 and produced the executable JAR. The Elastic Beanstalk form initially rejected an empty optional static-file mapping. Removing the blank row let the JAR deploy on Corretto 21 and Amazon Linux 2023.
5. Terminating the unused environment stops its EC2 instance and releases its associated resources, which avoids consuming more eligible usage or accruing charges after the lab.
