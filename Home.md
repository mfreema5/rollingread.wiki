Welcome to the rollingread wiki!


----

## Resetting Heroku

Get the database URL, by running: `heroku pg:info`

Reset the database with: `heroku pg:reset [database_URL]`

Then:
```
$ heroku run rake db:migrate

$ heroku run rake db:seed
```

And it should be live.