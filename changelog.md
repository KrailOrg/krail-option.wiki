
# Change Log for krail-option


# [0.16.2.0](https://github.com/davidsowerby/krail-option/tree/) (2018-05-12)

## Summary

- Serializable removed from Option interface, used at implementation level instead (otherwise MockOption needs to be Serializable and that is not easy).  Dependecies updated


## Issues closed
   None

## Detail

Serializable removed from Option interface, used at implementation level instead (otherwise MockOption needs to be Serializable and that is not easy).  Dependecies updated


---
---

# [0.16.1.0](https://github.com/davidsowerby/krail-option/tree/0.16.1.0) (2018-04-30)

## Summary

- OptionCache is transient


## Issues closed
   None

## Detail

OptionCache is transient


---
---

# [0.16.0.0](https://github.com/davidsowerby/krail-option/tree/0.16.0.0) (2018-04-03)

## Summary

- Various classes made Serializable
- DefaultOption is Serializable
- OptionKeyLocator made Serializable
- Update to krail-i18n:0.10.6.0 remvoving OptionContainerProvider from the Option API.  Also removed deprecated MessageFormat calls
- Change to MessageBus from MessageBusProvider
- krail-i18n:0.10.5.0 and Gradle wrapper to 4.4.1


## Issues closed
   None

## Detail

Various classes made Serializable


---

DefaultOption is Serializable


---

OptionKeyLocator made Serializable


---

Update to krail-i18n:0.10.6.0 remvoving OptionContainerProvider from the Option API.  Also removed deprecated MessageFormat calls


---

Change to MessageBus from MessageBusProvider


---

krail-i18n:0.10.5.0 and Gradle wrapper to 4.4.1


---
---

# [0.12.4.0](https://github.com/davidsowerby/krail-option/tree/0.12.4.0) (2018-01-10)

## Summary

- Moved to mbassador dependency to testCompile


## Issues closed
   None

## Detail

Moved to mbassador dependency to testCompile


---
---

# [0.12.3.0](https://github.com/davidsowerby/krail-option/tree/0.12.3.0) (2018-01-10)

## Summary

- Updated to use krail-i18n:0.10.4.0 which brings in revised eventbus-api.  Test modified to wait for async message


## Issues closed
   None

## Detail

Updated to use krail-i18n:0.10.4.0 which brings in revised eventbus-api.  Test modified to wait for async message


---
---

# [0.12.2.0](https://github.com/davidsowerby/krail-option/tree/0.12.2.0) (2017-10-21)

## Summary

- Removed direct dependency on option-api, krail-i18n updated (brings option-api with it)


## Issues closed
   None

## Detail

Removed direct dependency on option-api, krail-i18n updated (brings option-api with it)


---
---

# [0.12.1.0](https://github.com/davidsowerby/krail-option/tree/0.12.1.0) (2017-10-21)

## Summary

- Version updated
- TestOptionModule reinstated


## Issues closed
   None

## Detail

Version updated


---

TestOptionModule reinstated


---
---

# [0.12.0.0](https://github.com/davidsowerby/krail-option/tree/0.12.0.0) (2017-10-21)

## Summary

- Fix [6](https://github.com/KrailOrg/krail-option/issues/6) Tests corrected, missing method implemented in MockOption
- OptionCache is Singleton by default.  cache() and getValueFromCache() added


## Issues closed

### Fixes
- [6](https://github.com/KrailOrg/krail-option/issues/6) KayTee build: Unit Test failed
 

### Quality
- [2](https://github.com/KrailOrg/krail-option/issues/2) Improve MockCache
 


## Detail

Fix [6](https://github.com/KrailOrg/krail-option/issues/6) Tests corrected, missing method implemented in MockOption


---

OptionCache is Singleton by default.  cache() and getValueFromCache() added

Test coverage improved.  Fix [2](https://github.com/KrailOrg/krail-option/issues/2) MockCache removed as it serves no useful purpose


---
---

# [0.11.2.0](https://github.com/davidsowerby/krail-option/tree/0.11.2.0) (2017-10-18)

## Summary

- Corrected version
- Amended import for OptionChangeMessage
- OptionChangeMessage moved to API


## Issues closed
   None

## Detail

Corrected version


---

Amended import for OptionChangeMessage


---

OptionChangeMessage moved to API


---
---

# [0.11.1.0](https://github.com/davidsowerby/krail-option/tree/0.11.1.0) (2017-10-18)

## Summary

- Fix [3](https://github.com/KrailOrg/krail-option/issues/3) MockOption constructor made public
- Fix [5](https://github.com/KrailOrg/krail-option/issues/5) No call back event is now produced.  An OptionChangeMessage is sent via the GlobalBus instead
- Option sends a OptionChangeMessage via the GlobalBus when an option value is changed, or option level is deleted
- Removed Kotlin (not currently used), updated kaytee plugin and testutils


## Issues closed

### Tasks
- [3](https://github.com/KrailOrg/krail-option/issues/3) MockOption constructor should be public
 


## Detail

Fix [3](https://github.com/KrailOrg/krail-option/issues/3) MockOption constructor made public


---

Fix [5](https://github.com/KrailOrg/krail-option/issues/5) No call back event is now produced.  An OptionChangeMessage is sent via the GlobalBus instead


---

Option sends a OptionChangeMessage via the GlobalBus when an option value is changed, or option level is deleted


---

Removed Kotlin (not currently used), updated kaytee plugin and testutils


---
---
