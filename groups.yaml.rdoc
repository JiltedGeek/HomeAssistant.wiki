# Motion sensors
motion:
  name: bathroom_motion
  icon: mdi:motion-sensor
  entities: 
    - binary_sensor.0x00178801020097b7_occupancy

# Temperature sensors
sensor:
  name: toilet_temp
  icon: mdi:thermometer
  entities:
    - sensor.wc_temperature
