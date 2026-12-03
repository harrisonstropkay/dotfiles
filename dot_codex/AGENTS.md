Place your personal research artifacts outside of git.

## Lightwell OpenShift access

- Preprod uses a direct connection. Run `oc --context=preprod get pods`. The API is reachable from `lw1`. Direct access from the Mac is unverified and timed out in the last check.
- Prod uses the lab proxy configured in the cluster entry selected by the context. Run `oc --context=prod get pods`. An authenticated pod list succeeded from the Mac.
- Both cluster APIs are reachable from `lw1`, where authenticated pod access requires cluster credentials.
