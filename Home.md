# Overview
The extension provides cabality to run [OAuth 2.0 Device Authorization Grant](https://datatracker.ietf.org/doc/html/rfc8628) flow with Shibboleth IdP. The plugin requires Shibboleth IdP V5+, OIDC OP V4+ and OIDC Common V3+.

# Plugin installation
## Trustore
Truststore needs to be created only once. Download [truststore.asc](https://github.com/GEANT/shib-idp-profile/files/12495054/keys.txt) and set the plugin truststore key as:

`$IDP_HOME/credentials/fi.csc.shibboleth.plugin.oauth2.devicegrant/truststore.asc`

## Plugin

The plugin can then be installed by running

`$IDP_HOME/bin/plugin.sh -i https://github.com/CSCfi/shibboleth-idp-oauth2-deviceflow-extension/releases/download/v0.9.0-alpha.1/shibboleth-idp-plugin-oauth2-devicegrant-0.9.0-alpha.1.tar.gz`

### Plugin configuration files
As a result of successful installation following views/configuration files appear.

- `$IDP_HOME/conf/devicegrant.properties` - main configuration file.
- `$IDP_HOME/views/oauth2/devicegrant/authenticate-usercode.vm`- velocity template.
- `$IDP_HOME/views/oauth2/devicegrant/authenticate-end.vm`- velocity template.
- `$IDP_HOME/views/oauth2/devicegrant/authenticate-userapproval.vm`- velocity template.

Default language file missing from alpha.1 release is a known issue.
