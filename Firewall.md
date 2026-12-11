# Firewall Configuration — Maximum Restriction (Paranoid)

## 1. Overview

This profile applies the strictest practical application-level network access policy in InviZible Pro.

Unlike Tor, I2P, and DNSCrypt, the Firewall does not provide an anonymity network or encrypt network traffic. Its purpose is to minimize unnecessary network activity by controlling which applications are allowed to access specific network interfaces.

The primary security principle is **Default Deny**: applications should not receive network access unless it is required for their intended functionality.

This profile prioritizes:
- Minimum application network exposure.
- Strict per-application access control.
- Restricted mobile data and roaming access.
- Restricted local network access.
- Careful control of system application connectivity.
- Minimal unnecessary network permissions.

## 2. Firewall Interface

The Firewall provides three application filters:

| Category | Description |
|---|---|
| User | Installed user applications. |
| System | Android system applications and services. |
| All | Displays all applications. |

Each application has individual network permission controls.

| Interface | Function |
|---|---|
| LAN | Controls local network access. |
| Wi-Fi | Controls wireless network access. |
| Mobile Data | Controls mobile network access. |
| Roaming | Controls network access while roaming. |

Permissions can be managed individually or through bulk selection.

## 3. Maximum Restriction Policy

The profile follows a restrictive permission model.

### User Applications

- Block network access for applications that do not require connectivity.
- Allow Wi-Fi only for applications that need online functionality.
- Allow mobile data only when necessary.
- Keep roaming disabled unless explicitly required.
- Review applications with background network activity.
- Revoke unnecessary network access after installing new applications.

### System Applications

System applications must be reviewed separately.

Do not automatically block every system component. Android networking depends on multiple system services, and blocking essential components can disrupt connectivity and application functionality.

Preserve the network access required by:
- Android network management.
- DNS and connectivity services.
- Required system update components.
- Google Play Services, when required.
- Application notification and download dependencies.

The exact permissions depend on the Android version and installed system components.

## 4. Recommended Permission Strategy

| Application Category | LAN | Wi-Fi | Mobile Data | Roaming |
|---|---|---|---|---|
| Applications without network functionality | Block | Block | Block | Block |
| Offline applications | Block | Block | Block | Block |
| Applications requiring occasional Internet access | As required | Allow | Restrict | Block |
| Essential communication applications | As required | Allow | As required | Block |
| Essential Android networking services | As required | Allow | As required | As required |
| Unnecessary background applications | Block | Block | Block | Block |

These are policy recommendations, not universal Android defaults. Each application must be evaluated according to its actual dependencies.

## 5. Default Deny Approach

The recommended approach is to begin with restrictive permissions and selectively allow necessary connections.

1. Review the complete application list.
2. Identify applications that do not need network access.
3. Block unnecessary permissions.
4. Review system applications separately.
5. Preserve essential Android networking functionality.
6. Test applications after changing permissions.
7. Recheck permissions after installing new applications.

Do not assume that an application is safe to block simply because its name is unfamiliar.

## 6. Network Exposure Reduction

The Firewall reduces unnecessary network exposure by limiting the number of applications capable of initiating network connections.

This can help reduce:
- Unnecessary background communication.
- Unwanted telemetry connections.
- Unnecessary access to local network resources.
- Network activity from applications that do not need Internet access.

The Firewall does not independently prevent all tracking, identify malicious applications, or guarantee anonymity.

## 7. Interaction with Other Modules

| Module | Responsibility |
|---|---|
| Firewall | Controls application network permissions. |
| DNSCrypt | Provides encrypted DNS resolution. |
| Tor | Routes selected traffic through the Tor network. |
| I2P | Provides access to the I2P network. |
| DoMix | Routes DNSCrypt traffic through the Nym Mixnet using Pollux. |

These components perform different functions. Firewall restrictions do not automatically route application traffic through Tor, I2P, or Nym.

## 8. Performance Considerations

The Firewall is an access-control mechanism rather than a traffic-routing protocol.

Its purpose is not to optimize connection speed.

Application-level filtering generally introduces little processing overhead, although the exact impact depends on the Android implementation and active networking mode.

Separate Balanced and Maximum Performance profiles are therefore unnecessary for this Firewall configuration.

## 9. Verification Checklist

After applying the profile, verify:

1. Firewall is enabled.
2. Unnecessary user applications cannot access the network.
3. Wi-Fi permissions match the intended policy.
4. Mobile data permissions match the intended policy.
5. Roaming access is restricted.
6. Local network permissions are reviewed.
7. Essential Android networking services remain functional.
8. DNS resolution continues to work.
9. Required application notifications are delivered.
10. No essential system functionality has been unintentionally blocked.

## 10. Security Limitations

- Firewall restrictions do not encrypt network traffic.
- Firewall restrictions do not make an application anonymous.
- Blocking Internet access does not remove an application's local permissions.
- System services may provide network functionality to multiple applications.
- Some applications may stop working when required dependencies are blocked.
- A restrictive policy must be tested on the actual device.

## 11. Official References

- [InviZible Pro — Firewall Documentation](https://invizible.net/en/firewall/)
- [InviZible Pro — Official Help](https://invizible.net/en/help/)