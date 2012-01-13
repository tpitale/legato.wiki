    Legato::Management::Account.all(user)
    Legato::Management::WebProperty.all(user)
    Legato::Management::Profile.all(user)

    user.accounts
    user.web_properties
    user.profiles

    user.accounts.first.web_properties
    user.accounts.first.profiles
