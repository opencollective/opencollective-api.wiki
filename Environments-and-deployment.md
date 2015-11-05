Here's a summary of the current infrastructure and the environments.

## Naming

### Production
- Heroku web: `opencollective-prod-app`
- Heroku api: `opencollective-prod-api`
- S3 bucket name: `opencollective-prod`

### Staging
- Heroku web: `opencollective-staging-app`
- Heroku api: `opencollective-staging-api`
- S3 bucket name: `opencollective-staging`

### Test (localhost and circleci)
- S3 bucket name: `opencollective-test`

### Development (localhost)
- S3 bucket name: `opencollective-development`

## S3 Permissions

- Production: WIP
- Staging: 
  - `GetObject`: Only the referer `http://opencollective-staging-app.herokuapp.com/`
  - `GetObject/PutObject`: Only the referer `http://opencollective-staging-api.herokuapp.com/`
- Test/Development: Everyone can do all (information is not sensitive), To discuss

## Heroku remotes

```
# API
git remote add heroku-staging https://git.heroku.com/opencollective-staging-api.git
# APP
git remote add heroku-staging https://git.heroku.com/opencollective-staging-app.git
```

## Secrets

The JWT secrets have been generated with https://www.grc.com/passwords.htm