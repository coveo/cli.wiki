# What is an API Key?

In the context of the Coveo Platform, an API key is an access token carrying a certain set of privileges in a specific Coveo organization.
It allows the use of the Coveo APIs and can be used as an authentication method to use the CLI.

# How to create an API Key?

You can create one [programmatically](https://docs.coveo.com/en/82/manage-an-organization/create-an-api-key) or using the Coveo Administration Console. Refer to our [documentation](https://docs.coveo.com/en/1718/manage-an-organization/manage-api-keys) for detailed instructions on creating and managing API Keys.

# What privileges does my API Key need?

To use it with the CLI, your API-Key may require a various range of permissions depending on what you'll do with the CLI.

## `ui:create:*`

To use an API Key with the `ui:create` commands, you'll need the following permissions:
 - [Search Service - Impersonate](https://docs.coveo.com/en/1707/manage-an-organization/privilege-reference#impersonate-domain-1): Allowed
 - [Organization Service - API Keys](https://docs.coveo.com/en/1707/manage-an-organization/privilege-reference#api-keys-domain): View All and 'Can Create' checked 