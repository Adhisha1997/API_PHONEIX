                       How to run the project

1. Clone the project to local system :https://github.com/Adhisha1997/API_PHONEIX.git
2. Install node js and NPM from -   https://nodejs.org/en
3. Install Newman -  **npm Newman instal**
4. Install Newman reporter htmlextra-  npm install -g newman-reporter-htmlextra
5. Run newman command:
  ** newman run 'Phoenix.postman_collection.json' -e QA.postman_environment.json -r cli,htmlextra  --reporter-htmlextra-export newman/report.html           
**
