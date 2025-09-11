# Profile Configuration
The **OAUTH2.DeviceGrant** profile configuration bean enables support OAuth2 Device Grant flow.

**File(s)**: conf/relying-party.xml, conf/devicegrant.properties

## Activation

The following example enables OAUTH2.DeviceGrant profile for relying parties. The endpoints used are server's _idp/profile/oauth2/devicegrant/authorize_, _idp/profile/oauth2/devicegrant/authenticate_ and _idp/profile/oauth2/devicegrant/token_. This example must be applied in the _conf/relying-party.xml_.

    <bean id="shibboleth.DefaultRelyingParty" parent="RelyingParty">
        <property name="profileConfigurations">
            <list>
                ...
                <bean parent="OAUTH2.DeviceGrant" />
                ...
            </list>
        </property>
    </bean>



## OAUTH2.DeviceGrant Configuration

* **securityConfiguration** defaulting to a bean shibboleth.oidc.DefaultSecurityConfiguration. Default can be set with property _idp.security.oauth2.deviceflow.config_. 

* **deviceCodeLength** defaults to 16. Default can be set with property _devicegrant.deviceCode.defaultLength_.

* **userCodeLength** defaults to 6. Default can be set with property _devicegrant.userCode.defaultLength_.

* **accessTokenLifetime** of type Duration. Defaults to PT10M. Default can be set with property _devicegrant.accessToken.defaultLifetime_.

* **deviceCodeLifetime** of type Duration. Defaults to PT10M. Default can be set with property _devicegrant.deviceCode.defaultLifetime_.

* **additionalAudiencesForAccessToken** is a list of audiences set to access token. Default is none.

# Authorize and Token endpoint configuration
Authorize and Token endpoints expect clients to be authenticated. The default client authentication flow is 'OAuth2Client'. The list of allowed flows may be set with property _devicegrant.authn.flows_. 

