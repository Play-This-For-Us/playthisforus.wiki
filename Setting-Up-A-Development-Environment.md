The following instructions have been tested on Arch Linux and Mac OSX. For any other configurations, YMMV.

## Installing Core Dependencies
Before you begin development, you must install and configure the following core dependencies:
* [Ruby](https://www.ruby-lang.org/en/) ([Windows](https://rubyinstaller.org/))
* [PostgreSQL](https://www.postgresql.org/) (configuring for trusting anonymous login from localhost would make things easier)
* [Redis](https://redis.io/) ([Windows](https://github.com/rgl/redis/downloads))

If you encounter issues later where a JavaScript environment is requested, install [Node](https://nodejs.org/).

## Installing Bundler and Foreman
Once you have the core dependencies installed, run the following command

`gem install bundler foreman`

and then make sure that rubygem's bin directory is in your PATH.

## Installing Gem Dependencies
Enter the directory for the project and run the following command

`bundler install`

## Configuring the Environment
[Register an application with Spotify](https://developer.spotify.com/my-applications/) and make note of the client ID and secret.
Create a file called .env with the follwing contents (see [.env-example](https://github.com/Play-This-For-Us/playthisforus/blob/master/.env-example) for more, such as setting datbase username and password if needed):

    SPOTIFY_CLIENT_ID=your_spotify_client_id

    SPOTIFY_CLIENT_SECRET=your_spotify_client_secret

## Setting Up the Database
To setup the datbase, run the following commands:

`
foreman r rake db:create db:migrate
`

## Running the Application
To run the application on localhost:3000, run the following command

`
foreman s -p 3000
`

If successful, you can view the application at [http://localhost:3000/](http://localhost:3000/)