# Templating

Templating works on a limited basis - you create one variable representing either Group, Device, Sensor or Channel using the following syntax:

**(group|device|sensor|channel):(\\\*)|(group|device|sensor)=([a-zA-Z0-9\s-_]+)**

**Example 1: Show all groups**

To show all groups, create a variable named "group" with the query **group:\***
