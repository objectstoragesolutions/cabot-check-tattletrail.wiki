1. Download this project https://github.com/cabotapp/docker-cabot
2. Navigate to docker-cabot/conf/default.env and edit this file. Set up all needed properties.
   ### Important: 
   You should add your own application variables in order to use Tattletrail plugin.
   [default.env example](https://prnt.sc/q98twb)

   Mentioned environment variables are **Critical** for Tattletrail plugin, so be sure you have set them up.

   **Tattletrail_URL**: host, where Tattletrail API app can be found and currently hosting.
   As example valid Tattletrail_url app variable should look like this:

   * `Tattletrail_URL=https://{your_host}/api/v1/monitor`

   For REDIS_HOST,REDIS_PORT,REDIS_PASS use the same values you have used in Tattletrail app (check it docker-compose file).
   TattleTrail API use bearer token auth. If you want to be able to create new monitors, you should get this token according to TattleTrails applications variables and set this value after Redis app variables as:
AUTH_TOKEN=${YOUR_AUTH_TOKEN}.

Save changes and close.

3. Open dockerfile which is located in the same directory as docker-compose file. Add new command there:
   * `RUN pip install -i https://test.pypi.org/simple/ cabot-check-tattletrail==0.9.1`
It should look like [this](https://prnt.sc/q99qkw)

4. Navigate back to the folder with docker-compose file of Cabot.
   Run:
   * `docker-compose build`
   * `docker-compose up`

5. Enjoy!


For more information visit official [Cabot](https://cabotapp.com/) web site.

