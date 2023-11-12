To run the tests in watch mode for development, find the ID of the docker api container and exec into it with something like:
```
> docker exec -it ${container id} bash
```

Then:

```
> npm run test:watch
```

The [Jest testing framework](https://jestjs.io/docs/getting-started) is used and the tests will run when you save a test file.

