# What is an API Key?

In the context of the Coveo Platform, an API key is an access token carrying a certain set of privileges in a specific Coveo organization.
It can grant access to Coveo APIs and can be used as an authentication method to use the CLI.

# How to create an API Key?

The simplest way to create an API key is via [the Coveo Administration Console](https://docs.coveo.com/en/1718/#add-an-api-key), but you can also create one [programmatically](https://docs.coveo.com/en/82/manage-an-organization/create-an-api-key). Refer to our [documentation](https://docs.coveo.com/en/1718/manage-an-organization/manage-api-keys) for detailed instructions on creating and managing API Keys.

# What privileges does my API Key need?

The privileges you need to grant your API key depend on what you'll do with the CLI.

## `ui:create:*`

To use the `ui:create` commands, you'll need the following permissions on the target API key:
 - [Search Service - Impersonate](https://docs.coveo.com/en/1707/manage-an-organization/privilege-reference#impersonate-domain-1): Allowed
 - [Organization Service - API Keys](https://docs.coveo.com/en/1707/manage-an-organization/privilege-reference#api-keys-domain): View All and 'Can Create' checked 