Service C (Requests, Messaging and Reports) - Mostafa Makram (249032)
Evidence screenshots, 28 November 2026.

0-setup              Neon health check and the two test accounts logging in
1-api-tests          C01-C24 from docs/service-c-tests.http (REST Client). File name = test ID, scenario, status code. All passed.
2-ui-flow            Browser flow with two accounts (first local version): request, reserve, accept, sold, completed, cancel, decline, closed thread, report
3-cloud-floci        Service C on Floci: Lambda campus-requests-api, API Gateway routes, IAM inline policy, health through API Gateway,
                     SQS events (from the local backend and from the Lambda), dead-letter queue, CloudWatch logs
4-github             Pull requests #1 (Service A) and #2 (Service C) reviewed and merged; personal private repository
5-final-deployment   Final one-laptop deployment: one API with Service A and C routes, both Lambdas, SQS queues
