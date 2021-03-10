# Preparation

1. Clone repository - [arjanvillon/expense-tracker-api](https://github.com/arjanvillon/expense-tracker-api/)
2. Start in `develop` branch and make sure base from here when working on features
3. Deploy to `production` by merging to `develop`

## Workflow
```
cd {api repository}
docker-compose up --build
# api app is now running on localhost:8000
# also run
docker-compose exec backend python manage.py makemigrations
docker-compose exec backend python manage.py collectstatic
# to create superuser
docker-compose exec backend python manage.py createsuperuser
```



