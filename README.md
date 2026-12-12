# Sunlight monitoring with Particle and IFTTT

SIT210 Task 3.2C · Analogue sensing · Cloud events

[View the firmware stored as text](SIT210-Task3.2C-ParticleIFTTT.txt)

The firmware samples a light sensor and distinguishes bright and shaded conditions. It publishes separate private Particle events so an external automation can respond to each condition.

## Integration boundary

Particle publishes the events. An IFTTT applet handles the downstream action. Compare the event names in the firmware with the configured triggers, then test under both lighting conditions.
