The easiest way to use cabot-tattletrail check plugin is to use dockerfile.
As example you can use this [dockerfile](https://github.com/DBondarchukOpinov8/cabot-tattletrail/blob/master/Dockerfile)

Another way to use cabot-tattletrail check plugin is to use Cabot docker-compose file and then patch it with our plugin.
How to do it?
1. Download this project https://github.com/cabotapp/docker-cabot
2. Navigate to docker-cabot/conf/default.env and edit this file. Set up all needed properties.
   ### Important: 
   You should add your own application variables in order to use Tattletrail plugin.
   [defailt.env example](https://prnt.sc/q98twb)

   Tagged environment variables are **### Critical** for Tattletrail plugin, so be sure you have set them up.

   Tattletrail_url: host, where Tattletrail API app can be found and currently hosting.
   As example valid Tattletrail_url app variable should look like this:

   * `Tattletrail_URL=https://{your_host}/api/v1/monitor`

   For REDIS_HOST,REDIS_PORT,REDIS_PASS use the same values you have used in Tattletrail app (check it docker-compose file).

3. Navigate to folder with Cabot docker-compose file. Run commands:
   * `docker-compose build`
   * `docker-compose up`

   After successful executing check which container name has Cabot app (`docker container ls` and find it in the list, it has docker-cabot_web_1 name or similar one). Use it container name for the next step

4. Create new empty folder and inside it new Dockerfile. Type in next commands:

   * `FROM cabotapp/cabot:latest`

   * `RUN pip install -i https://test.pypi.org/simple/ cabot-check-tattletrail==0.9.0`

   Save it. Navigate to folder with this dockerfile using command window. Run command:
   * `docker build -t {YOUR_CABOT_APP_IMAGE_NAME} .`

5. Navigate back to the folder with docker-compose file of Cabot.
   Run again:
   * `docker-compose build`
   * `docker-compose up`

6. Enjoy!


For more information visit official [Cabot](https://cabotapp.com/) web site.

