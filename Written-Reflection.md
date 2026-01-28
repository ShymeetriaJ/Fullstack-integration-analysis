# Reflection Questions and Responses

# 1 CORS Explained: In your own words, explain what a CORS error is and why it occurs in a typical MERN stack application with separate client and server repositories. Describe two different strategies a developer could use to resolve CORS issues during local development.

A CORS error is an error that occurs when permission has not been granted. More specifically a frontend application is trying to fetch some type of data from the backend application but the browser blocks the fetch by throwing a CORS error because the backend hasn't given permission that the frontend application can communicate with it.

A CORS error typically happens within MERN stack applications because the browser is on alert or recognizing cross-origin resource sharing if the protocol, domain, and ports are different. For example the frontend application might be hosted on localhost:3000 but its trying to fetch data from localhost:5000.

One strategy a developer could use to resolve CORS issues is to write the code in the server to except requests from a specific domain. This would be like coding the server to pre-grant permission upon request from the specific domain. Another strategy would be to use a proxy to trick the browser into thinking that both the backend and frontend is on the same origin. The proxy acts like a buffer or a fencer in disguise between the frontend domain and the backend domain which causes the browser to not be alarmed when requests from different domains are made. 

# 2 Environment Management: Why is it considered a bad practice to hardcode API URLs directly into client-side React code? Explain how environment variables (.env files) help solve this on both the client (REACT_APP_...) and server (dotenv package).

Its considered a bad practice because you would have to change the code every time you deployed your application and you would have to remember to change it back for local development. You could also run the risk of accidentally deploying with the wrong url. Environment variable help to solve this by storing configuration values in separate .env files instead of directly in code.

# 3 Data Fetching Trade-offs: The lessons covered both the native fetch API and the axios library for making API requests. Based on the resources and your own understanding, describe one key advantage of using axios over fetch for a complex application.

One key advantage of using axios over fetch is the error handling. Axios rejects the promise for any error status and fetch only rejects on network failures. This means that you would have to manually check for different error codes.