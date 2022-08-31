```bash
$ git clone https://github.com/progressively-crew/progressively
$ cd progressively
$ mv ./packages/backend/.env.example ./packages/backend/.env
$ mv ./packages/frontend/.env.example ./packages/frontend/.env
$ docker-compose up -d
```

You can now open http://localhost:3000/welcome to create your admin user.

<img width="1440" alt="Welcome screen from Progressively" src="https://user-images.githubusercontent.com/3874873/187466441-1cde3843-808f-4735-b0f3-29003b208b89.png">


If you're interested in a more detailed explanation of everything that is happening during this process, you can check the [developer guide](https://github.com/progressively-crew/progressively/blob/master/DEV_SETUP.md).
