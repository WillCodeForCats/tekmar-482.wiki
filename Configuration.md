## Minimal Home Assistant Config for Add-On

If you're running the add-on on a separate system because your Home Assistant server and Tekmar 482 are in different physical locations, you can use a minimal Home Assistant `configuration.yaml` just to run the packet server add-on.

```
# Disable default config
#default_config:

# Minimal config for tekmar-packetserv
config:
frontend:
system_health:
usb:
```