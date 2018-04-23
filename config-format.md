`use strict`;
const pJson = require(`./package.json`);

module.exports = {
  /**
   * Application configuration section
   * http://pm2.keymetrics.io/docs/usage/application-declaration/
   */
  apps : [

    // First application
    {
      name      : pJson.name,
      script : pJson.main,
      env: {
        COMMON_VARIABLE: 'true',
        args: ["--ignore-watch=\.git|node_modules"],
        watch : true,
        PORT : "3000"
      },
      env_dev : {
        NODE_ENV: `dev`
      },
      env_production : {
        NODE_ENV: 'prod'
      }
    }, 
    {
      name : 'cron-task', 
      script : pJson.main,
      env: {
        COMMON_VARIABLE: 'true',
        WITH_SCHEDULE: "1",
        args: ["--ignore-watch=\.git|node_modules"],
        watch : true,
        PORT : "3001"
      },
      env_dev : {
        NODE_ENV: `dev`,
        SERVER_KEY: ''
      },
      env_production : {
        NODE_ENV: 'prod',
        SERVER_KEY: ''
      }
    }
  ]
}
