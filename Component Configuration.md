### Component Configuration Tool

GUI through which the deployer of a component (device or service) can provide appropriate values for all configurable parameters that are necessary for the deployment of a component in an actual deployment unit.

The component configuration is connected to the Semantic Interoperability Layer (SIL), in order to store the deployment-specific configuration.

### Deploy of the application

You can run it using the following command:

**docker run -p [PORT]:8080 -e CLIENT_ID='[CLIENT-ID]' -e SIL_URL='[SIL-URL]' docker-activage.satrd.es/component-configuration:1.0**

* **CLINET-ID**: Client ID with whom we are registered in the SIL.
* **SIL-URL**: URL where the SIL is deployed.