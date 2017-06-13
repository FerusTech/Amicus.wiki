# Configure Amicus Core

```hocon
# This is the default data-store configuration for all Amicus plugins.
default {
    # Available Options:
    #   - json
    #   - sqlite
    #   - mysql
    data-store = "sqlite"

    # MySQL is the only data-store that requires configuration.
    # If no configuration is given, the below are defaulted to.
    mysql {
        host = "localhost"
        port = 3306
        # @plugin-id@ will be replaced with the ID of the plugin
        # using this data-store. If your host restricts you to a
        # single MySQL database, Amicus plugins shouldn't conflict
        # with each other, so feel free to change this to whatever
        # you need.
        database = "@plugin-id@"
        username = "root"
        password = ""
    }
}

# Now that the default configuration is out of the way,
# what if you wanted to use a different storage for one
# of the Amicus plugins?
#
# Available subgroups:
#   - chat
#   - marriage
#   - skills
#   - magic
#
# Other than changing the key name, the hierarchy
# of the subgroup configurations will directly
# mirror `default`.
#
# chat {
#     data-store = "sqlite"
# }
```