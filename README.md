# Tami 4 Edge / Edge+ API in Python
![GitHub release](https://img.shields.io/github/v/release/Guy293/Tami4EdgeAPI)
![workflow](https://github.com/Guy293/Tami4EdgeAPI/actions/workflows/python-publish.yml/badge.svg)

### **Available as a native integration in Home Assistant!**

[![tami4.png](https://i.postimg.cc/GhywJQDz/tami4.png)](https://postimg.cc/Tpf4TnCW)

Tami4EdgeAPI can be used to control Strauss'es Tami4 Edge / Edge+ devices.  
You can boil the water, prepare drinks, get information about the filter or UV light  and other information about the device.

## Installing

```sh
pip install Tami4EdgeAPI
```

## Authenticating

You first need to obtain a ``refresh_token`` by requesting an sms code to the phone you registered to the app with.
```py
from Tami4EdgeAPI import Tami4EdgeAPI

# You must add the country code!
phone_number = "+972xxxxxxxxx"

Tami4EdgeAPI.request_otp(phone_number)
otp_code = input("Enter OTP: ")
refresh_token = Tami4EdgeAPI.submit_otp(phone_number, otp_code)
```
Store the ``refresh_token`` somewhere safe, you will use it to authenticate with the API.

## Usage

```py
edge = Tami4EdgeAPI(refresh_token)
print(f"Bar Name: {edge.device_metadata.name}, Firmware Version: {edge.device_metadata.device_firmware}")
```

### Boil Water
```py
edge.boil_water()
```

### Get User Drinks
```py
device = edge.get_device()
for drink in device.drinks:
  print(drink.name)
```

### Prepare A Drink
```py
edge.prepare_drink(drink)
```

### Get Filter / UV Information
```py
water_quality = device.water_quality
water_quality.uv.last_replacement
water_quality.uv.upcoming_replacement
water_quality.uv.installed
water_quality.filter.milli_litters_passed
```

### Get / Set Device Configuration
```py
configuration = edge.get_configuration()
configuration["lightning"]  # note the spelling, this is the LED lighting
```

Set one or more properties. Unspecified properties are preserved, so there is
no need to send the full configuration back:
```py
edge.set_configuration(lightning=False)
edge.set_configuration(childLock=True, nightMode=False)
```

The properties returned vary between firmware versions. On firmware 4.1.29 they
are `lightning`, `childLock`, `nightMode`, `energySaveMode`, `smartHeatingMode`,
`buttonsSound`, `pushAndDrink`, `connectivityEnabled`, `boilingTemp`,
`languageSetting` and `wifiName`.

Note that a write takes a few seconds to become visible: calling
`get_configuration()` immediately after `set_configuration()` will still return
the old value.

`connectivityEnabled` is returned by `get_configuration()` but cannot be set:
`set_configuration()` raises `UnsafeConfigurationException` if you pass it,
since disabling it may take the device off the cloud, which is the only channel
able to turn it back on.
