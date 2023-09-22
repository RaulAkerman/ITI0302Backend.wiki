![Untitled_Diagram.drawio](uploads/2cdb24b221e173fae7aced5b27e9b093/Untitled_Diagram.drawio.png)  

The server is running on an ubuntu based server. For the server installation walkthrough go to [THIS](Serveri-seadistamine) page: (------). Gitlab CI/CD (continuous integration) is used for automatic build and deploy processes when the main branches of front- or backend projects are updated. Gitlab runner, nginx, npm and docker must be installed on the server to make this possible. 

Gitlab-ci builds a jar file for backend with maven and runs it in a docker image using docker-compose. Gitlab-ci creates production-build files for frontend with npm and nginx serves them.

Nginx is used to serve frontend files and redirect end users to their desired endpoints. Backend is connected to the frontend by using nginx as a reverse proxy. The database (PostgreSQL) is stored on a separate docker image from the back- and frontend.