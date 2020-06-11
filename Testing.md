CampaignGenerator has thorough unit test coverage and test cases to ensure code quality and reliability. However, the end-to-end test hasn't been configured yet which might be one of the goal in the roadmap.

To run unit test, see the following commands:

``` Bash
make test
# or
ng test
# or
npm run test
```

The unit test, as well as code linting, is triggered on every commit build. And the code coverage result will be uploaded to [CodeCov](https://codecov.io/gh/Liang-Hsuan/CampaignGenerator). Even in the [Docker build pipeline](https://hub.docker.com/r/leonma333/campaign-generator) will run the test to ensure the image is safe to be published.