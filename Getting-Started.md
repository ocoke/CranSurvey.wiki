> ⚠ Warning: CranSurvey is under the Alpha test, there might be Breaking Changes in the future!

## Deployment

> 📝 CranSurvey based on Nitro, supports Serverless deployment and is compatible with multiple types of databases.

> During the Alpha testing, we recommend that you deploy CranSurvey on the server from the source to make sure you're up to date.

### Running on server

- First, clone the repository on GitHub to local.

```bash
git clone https://github.com/oCoke/CranSurvey.git
cd CranSurvey
```

- Use `Yarn` to install dependencies.

```bash
yarn install
```

- Edit the environment variable to configure the database.

```bash
touch .env
```

> For example, by using the [`Node.js Filesystem`](https://unstorage.unjs.io/drivers/fs#nodejs-filesystem) as your database, your `.env` file will be:

```env
db_name=fs
# the directory to store your data.
db_config={"base":"./.tmp"}
```

Although some databases may not need `db_config` to setup, please leave it in JSON format.

```env
# Only use memory storage under development!
db_name=memory
db_config={}
```

- Build CranSurvey

```bash
yarn build
```

- (Run/Preview) CranSurvey on your server

```bash
yarn preview
```