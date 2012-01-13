1. [Getting an OAuth2 Token](https://github.com/tpitale/legato/wiki/OAuth2-and-Google)
2. Create a Model

        class Exit
          extend Legato::Model
  
          metrics :exits, :pageviews
          dimensions :browser
        end

3. Select a Profile
4. Query for Results