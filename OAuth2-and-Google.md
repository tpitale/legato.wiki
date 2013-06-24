# Getting an OAuth

Assuming your application will simply use Google Analytics, the following are instructions on how to generate a read-only OAuth token for access to Google.

## Registering for API Access with Google OAuth

* Go to the [Google API Console](https://code.google.com/apis/console/)
* Create a new Project and name it accordingly
* Turn on the **Google Analytics** access
* Click **API Access** in the left column
* Click **Create an OAuth**
    * Enter a product name, and add an optional logo
    * Click next
    * Select Installed Application (for testing) or Web Application (for deployed web apps)
    * Click create client id
* Make sure your **Redirect URI**s include `http://localhost`, exactly that way.
* On the API Access page, find **Client ID** and **Client secret**.

## Generate token

The following are instructions about how to generate the auth code you will need in your final application.  First install `oauth2`.

    $ gem install oauth2

We will store the secure keys in environment variables as this is a good practice for your application, but it would be trivial to use a configuration file if that is your preference.

    $ export LEGATO_OAUTH_CLIENT_ID='your_client_id_from above'
    $ export LEGATO_OAUTH_SECRET_KEY='your_secret_key_from above'

Start up the Ruby console

     $ irb
     > require 'oauth2'

Create an OAuth client object

    > client = OAuth2::Client.new(ENV['LEGATO_OAUTH_CLIENT_ID'], ENV['LEGATO_OAUTH_SECRET_KEY'], {
    >   :authorize_url => 'https://accounts.google.com/o/oauth2/auth',
    >   :token_url => 'https://accounts.google.com/o/oauth2/token'
    > })

Create the authorize URL.

    > client.auth_code.authorize_url({
    >   :scope => 'https://www.googleapis.com/auth/analytics.readonly',
    >   :redirect_uri => 'http://localhost',
    >   :access_type => 'offline'
    > })

The above will output a URL string.  Copy this and **go to it in your browser**.  Google will ask you to authorize this new token.  Then it will take you to a URL like the following, and you should copy the `your_new_auth_code` part.

    http://localhost/?code=your_new_auth_code

Get out of the Ruby console, and set the new auth code in an environment variable.

    $ export LEGATO_OAUTH_AUTH_CODE='your_new_auth_code_from above'

## Final code in your application

Now we have all the parts we need for the application, so you can include this code in your application.

    client = OAuth2::Client.new(ENV['LEGATO_OAUTH_CLIENT_ID'], ENV['LEGATO_OAUTH_SECRET_KEY'], {
      :authorize_url => 'https://accounts.google.com/o/oauth2/auth',
      :token_url => 'https://accounts.google.com/o/oauth2/token'
    })
    client.auth_code.authorize_url({
      :scope => 'https://www.googleapis.com/auth/analytics.readonly',
      :redirect_uri => 'http://localhost',
      :access_type => 'offline'
    })
    access_token = client.auth_code.get_token(ENV['LEGATO_OAUTH_AUTH_CODE'], :redirect_uri => 'http://localhost')

    response_json = access_token.get('https://www.googleapis.com/analytics/v3/management/accounts').body
  
    JSON.parse(response_json)

## Or if you have already gathered and saved the access token earlier
    token = 'A_TOKEN_I_ALREADY_HAVE'
    client = OAuth2::Client.new(ENV['LEGATO_OAUTH_CLIENT_ID'], ENV['LEGATO_OAUTH_SECRET_KEY'], {
      :authorize_url => 'https://accounts.google.com/o/oauth2/auth',
      :token_url => 'https://accounts.google.com/o/oauth2/token'
    })
    client.auth_code.authorize_url({
      :scope => 'https://www.googleapis.com/auth/analytics.readonly',
      :redirect_uri => 'http://localhost',
      :access_type => 'offline'
    })
    access_token = OAuth2::AccessToken.from_hash 2client, {:access_token => token}
