Development Seed is building a web-based catalog that stores local jurisdictions' pollworking information. The catalog will include information about various jurisdictions and their sign up/recruitment policies for poll workers.

The catalog is built using Amazon API Gateway and Lambda functions. The API Gateway will provide the public interface of the API. URI paths and methods are defined in the API Gateway. The benefit is in the lower cost and the ability to expand service along with traffic.

The logics are run on Amazon Lambda Functions. Each lambda function will handle a specific endpoint, serves appropriate response and connect to a data store, if necessary, to perform queries or update data.
