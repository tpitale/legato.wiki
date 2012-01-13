1. [Getting an OAuth2 Token](https://github.com/tpitale/legato/wiki/OAuth2-and-Google)
2. Create a Model

        class Exit
          extend Legato::Model
  
          metrics :exits, :pageviews
          dimensions :browser
        end

3. Create a User

        user = Legato::User.new(access_token) # access_token from step #1

4. Select a Profile

        profile = user.profiles.first

5. Query for Results

        profile.exit.each {|result| p result}
