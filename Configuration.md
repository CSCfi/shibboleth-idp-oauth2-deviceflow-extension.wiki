### Overview
The **OAUTH2.Device** profile configuration bean enables support OAuth2 Device Flow.

**File(s)**: conf/relying-party.xml

### Activation

The following example enables this profile for RPs to access it in this server's _idp/profile/oauth2/device/authorize_, _idp/profile/oauth2/device/authenticate_ and _idp/profile/oauth2/device/token_ -endpoints. This example must be applied in the _conf/relying-party.xml_.

    <bean id="shibboleth.DefaultRelyingParty" p:responderIdLookupStrategy-ref="profileResponderIdLookupFunction" parent="RelyingParty">
        <property name="profileConfigurations">
            <list>
                ...
                <bean parent="OAUTH2.Device" />
                ...
            </list>
        </property>
    </bean>



### OAUTH2.Device Configuration

* **securityConfiguration** defaulting to a bean shibboleth.oidc.DefaultSecurityConfiguration. Default can be set with property _idp.security.oauth2.deviceflow.config_. 

* **postAuthenticationFlows** of type List&lt;String&gt;. Ordered list of profile interceptor flows to run after successful authentication.

* **authenticationFlows** of type List&lt;String&gt;. List of available authentication flows for the profile.

* **defaultAuthenticationMethods** of type List&lt;Principal&gt;. Ordered list of Java Principals to be used to select appropriate login flow(s) to attempt, in the event that a relying party does not signal a preference. 

* **tokenEndpointAuthMethods** of type Collection&lt;String&gt;: The comma-separated list of supported _token_endpoint_auth_method_s_ for this profile. Default: _client_secret_basic_,_client_secret_post_,_client_secret_jwt_,_private_key_jwt_. Can be set with property _idp.oauth2.deviceflow.tokenEndpointAuthMethods_.

* **accessTokenLifetime** of type Duration. Defaults to PT10M. Default can be set with property _idp.oauth2.deviceflow.accessToken.defaultLifetime_.

* **deviceCodeLifetime** of type Duration. Defaults to PT10M. Default can be set with property _idp.oauth2.deviceflow.deviceCode.defaultLifetime_.

* **deviceCodeLength** defaults to 16. Default can be set with property _idp.oauth2.deviceflow.deviceCode.defaultLength_.

* **userCodeLength** defaults to 6. Default can be set with property _idp.oauth2.deviceflow.userCode.defaultLength_.

* **deviceCodeLifetime** of type Duration. Defaults to PT5S. Default can be set with property _idp.oauth2.deviceflow.deviceCode.defaultLifetime_.

* **encodeConsentInTokens** of type Boolean. Defaults to false. Default can be set with property _idp.oidc.encodeConsentInTokens_.

* **encodedAttributes** is a comma limited list of attribute identifiers. Defaults to none. Can be set with property _idp.oidc.encodedAttributes_.