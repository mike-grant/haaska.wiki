## Customization

Sometimes the "friendly name" or "display category" of an entity in Home Assistant differs from what you'd actually like to call that entity when talking to Alexa. Home Assistant provides a mechanism to define a custom name for an entity that will be used via Alexa. This is achieved by adding an entity_config to the [alexa component](https://home-assistant.io/components/alexa/#smart-home) configuration entity in your configuration file.

```yaml
alexa:
  smart_home:
    entity_config:
      light.kitchen:
        name: Custom name for Alexa
        display_categories: LIGHT
        
```
If there's an entity you'd like to hide from haaska, you can do that by adding the entity to the `exclude_entities` section of the [alexa component](https://home-assistant.io/components/alexa/#smart-home) configuration e.g.:

```yaml
alexa:
  smart_home:
    filter:
      exclude_entities:
        - light.kitchen
```
