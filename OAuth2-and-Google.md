# Getting an OAuth2 Token #

## Registering for an OAuth2 Client Account with Google ##

* Go to the [API Console](https://code.google.com/apis/console#access)
* Create a new Project
* Click API Access in the left column
* Click Create an OAuth 2.0 client ID
* Enter a product name, and add an optional logo
* Click next
* Select Installed Application (for testing) or Web Application (for deployed web apps)
* Click create client id
* Hang onto the client id and secret

## Install and Require the oauth2 Gem ##

## Create an OAuth2 Client instance ##

    client = OAuth2::Client.new(YOUR_CLIENT_ID, YOUR_SECRET, {
      :authorize_url => 'https://accounts.google.com/o/oauth2/auth',
      :token_url => 'https://accounts.google.com/o/oauth2/token'
    })

## Get and Visit the Authorize URL ##

    client.auth_code.authorize_url({
      :scope => 'https://www.googleapis.com/auth/analytics.readonly',
      :redirect_uri => 'http://localhost'
    })

## Copy the Token "code=" from the URL ##

    access_token = client.auth_code.get_token('somecodefromtheurl',:redirect_uri => 'http://localhost')

## Test out your new Access Token ##

    json = access_token.get('https://www.googleapis.com/analytics/v3/management/accounts').body
    p JSON.parse(json)

