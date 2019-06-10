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

* **securityConfiguration** of type [SecurityConfiguration](https://build.shibboleth.net/nexus/service/local/repositories/site/content/java-identity-provider/3.3.1/apidocs/net/shibboleth/idp/profile/config/SecurityConfiguration.html) defaulting to a bean shibboleth.oidc.DefaultSecurityConfiguration. 

* **postAuthenticationFlows** of type List&lt;String&gt;. Ordered list of [profile interceptor flows](https://wiki.shibboleth.net/confluence/display/IDP30/ProfileInterceptConfiguration) to run after successful authentication.

* **authenticationFlows** of type List&lt;String&gt;. List of available authentication flows for the profile.

* **defaultAuthenticationMethods** of type List&lt;Principal&gt;. Ordered list of Java Principals to be used to select appropriate login flow(s) to attempt, in the event that a relying party does not signal a preference. **Not supported yet.**

* **tokenEndpointAuthMethods** of type Collection&lt;String&gt;: The comma-separated list of supported _token_endpoint_auth_method_s_ for this profile. Default: _client_secret_basic_,_client_secret_post_,_client_secret_jwt_,_private_key_jwt_. Can be configured with _idp.oidc.tokenEndpointAuthMethods_ -propertiy in _conf/idp.properties_.

* **accessTokenLifetime** of type Duration. Defaults to PT10M.

* **deviceCodeLifetime** of type Duration. Defaults to PT10M.

* **deviceCodeLength** defaults to 16.

* **userCodeLength** defaults to 6.

* **deviceCodeLifetime** of type Duration. Defaults to PT5S.