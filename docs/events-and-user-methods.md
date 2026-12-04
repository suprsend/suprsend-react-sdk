# Events and User methods

### Prerequisites

- Integrate [SuprSendProvider](../README.md#integration) in your application.

### Call track and user update methods

```typescript
import { useSuprSendClient } from '@suprsend/react';

const suprSendClient = useSuprSendClient(); // get the client

suprSendClient.track('TEST_EVENT'); // trigger event
suprSendClient.user.addEmail('noone@example.com'); // user method
```

Detailed documentation of events and user methods is available [here](https://docs.suprsend.com/docs/js-events-and-user-methods).

### Set user location

`suprSendClient.user.setLocation` sends the user's current location to SuprSend. The location is recorded against the active tenant (the `tenantId` passed to [SuprSendProvider](../README.md#integration)), or against the `default` tenant if none is set.

```typescript
import { useEffect } from 'react';
import { useSuprSendClient } from '@suprsend/react';

function LocationTracker() {
  const suprSendClient = useSuprSendClient();

  useEffect(() => {
    navigator.geolocation.getCurrentPosition(async (position) => {
      const response = await suprSendClient.user.setLocation({
        lat: position.coords.latitude,
        lng: position.coords.longitude,
        accuracy_m: position.coords.accuracy,
        recorded_at: new Date(position.timestamp).toISOString(),
        permission: 'while_using',
      });

      if (response.status === 'error') {
        console.error(response.error);
      }
    });
  }, [suprSendClient]);

  return null;
}
```

| Properties   | Description                                                                                                                                                                            |
| :----------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| lat\*        | Latitude, between -90 and 90.                                                                                                                                                          |
| lng\*        | Longitude, between -180 and 180.                                                                                                                                                       |
| accuracy_m\* | Accuracy radius in meters, must be 0 or more. Locations with accuracy worse than 500 meters are accepted but dropped by SuprSend as low accuracy.                                      |
| recorded_at  | Time the location was captured, as an ISO 8601 date string. Defaults to the current time.                                                                                              |
| permission   | Location permission state: `always`, `while_using`, `denied`, `restricted`, `prompt` or `unknown`. Browsers report only granted, denied or prompt, so pass `while_using` when granted. |

The `LocationPayload` and `LocationPermission` types are exported from `@suprsend/react`.

If you are using a userToken, make sure the active tenant matches `scope.tenant_id` passed while creating [userToken](https://docs.suprsend.com/docs/client-authentication#2-creating-signed-user-jwt-token) else error will be thrown due to scope mismatching. See the [web-sdk docs](https://github.com/suprsend/suprsend-web-sdk/blob/main/docs/events-and-user-methods.md#set-location) for full details.
