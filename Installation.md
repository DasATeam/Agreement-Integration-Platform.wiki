# First time

1. Install [RVM](https://rvm.io/), Ruby 2.3, dan Ruby on Rails di environment Anda. Sangat disarankan menggunakan UNIX (OS X atau Linux).
2. Clone [repository ini](https://github.com/DasATeam/Agreement-Integration-Platform).
3. Masuk ke dalam folder repository dan jalankan `bundle install` di Terminal.
4. Jalankan `rake db:migrate` di Terminal.
5. Jalankan `rake db:seed` di Terminal.
6. Jalankan server WEBrick dengan menjalankan perintah `rails server` di Terminal.

# Reset database

1. Masuk ke dalam folder repository dan jalankan `bundle install` di Terminal.
2. Jalankan `rake db:migrate` di Terminal.
3. Jalankan `rake db:reset` di Terminal.
4. Jalankan server WEBrick dengan menjalankan perintah `rails server` di Terminal.