Currently, Rambo is able to generate tests for a basic API with a GET route on a single collection. It needs additional features to bring it to an MVP. This page outlines some of the upcoming challenges.
### Testing
Current Rambo tests involve comparing Rambo output to fixture files. However, the latest version of the [JSON Test Data](https://github.com/danascheider/json_test_data) gem throws a wrench in this approach by generating data randomly. We will need to find a more robust way to test Rambo that either doesn't rely on specific data values or stubs the output of JSON Test Data.

Although there is comprehensive test coverage testing that Rambo generates the expected output, there are currently no tests that verify the generated tests actually work properly. We will need to determine a way to test this output.
### Generation of Test Data
Stay tuned!