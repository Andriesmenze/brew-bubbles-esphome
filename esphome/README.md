# Brew Bubbles for ESPHome

ESPHome configuration for the Brew Bubbles shield on a Wemos D1 Mini.

```bash
cp secrets.example.yaml secrets.yaml   # then fill it in
esphome run brewbubbles1.yaml --device COM3   # first flash over USB
esphome run brewbubbles1.yaml                  # later updates over Wi-Fi
```

Setup, entities and the differences from the 2.2.3 firmware are described in
[docs/esphome/index.md](../docs/esphome/index.md).
