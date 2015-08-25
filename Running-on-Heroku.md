Running on such Platform as a Service solutions like [Heroku](https://heroku.com/) is super easy, as you can see on <https://mtsar.herokuapp.com/>.

1. `git clone https://github.com/dustalov/mtsar.git` && `cd mtsar`
2. `heroku apps:create my_mtsar_instance`
3. `heroku git:remote -a my_mtsar_instance`
4. `heroku addons:create heroku-postgresql:hobby-dev`
5. `git push heroku master`

All the above mentioned operations can be done using the [Heroku Dashboard](https://dashboard.heroku.com/).