**Note:** This behaviour is experimental and will be changed

This happens often that libraries such as lodash are being used to facilitate the process of development. You have two choices to deal with external libraries:
1. You want to include these libs with your code and ship them all together. In this case you do nothing and let bundler include them automatically
2. You make them dependencies and they must be imported along with your library once they are being consumed by an app:
  Create a new section `externals` in `bundlerOptions` and defined them as following example:
    ```json
    {
      "bundlerOptions": {
        ...
        "externals": {
          "angular2-jwt": "angular2JWT",
          "lodash": "_"
        }
      }
    }
    ```