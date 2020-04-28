**Status:** Draft

**Related Issues:** [Issue 4712](https://github.com/pravega/pravega/issues/4712)

## The new scheme

The new naming scheme looks has the following structure: `{namespace}.{entity}.{unit*}.{qualifier*}`.

Here are a few examples: 

|Sample Configuration Name & value| Namespace| Entity configured| Unit | Qualifier |
|:----------------------------|:-------------|:-----|:---------------:|:---------------:|
| `controller.container.count`=`4`| `controller` | `container` | `count` | |

* `controller.cluster.name`: 

## Guidelines
1. Structure configuration names hierarchically from left to right. Example: 


A few examples are listed below: 

* 




