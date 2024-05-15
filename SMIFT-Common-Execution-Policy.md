The SMIFT Common Execution Policy, also known as _SCEP_, is a set of rules devised by SMIFT to ensure fault tollerance, transaprency and fairness in interserver transactions.

SCEP is heavily version dependent. Different SMIFTP versions may implement different SCEP revisions.

**NOTE:** Full SCEP compliance is **stricly required** in SMIFT Client/Server development.

# Version History
- [SCEP 1.0](#version-1.0)

# Version 1.0

## SMIFTP Reference
This revision of SCEP is relevant for SMIFTP version 0.1.

## Terminology
| Term | Meaning |
| - | - | 
| Server | Minecraft/Game Server |
| SMIFT Routing Server | The server software acting as SMIFT middleman |
| Execution Party | The institution responsible for settling a transfer |

## Transfer creation and settlement
### Message sequence
A transfer is always initiated by a server (called `Sender`) by issuing a `TRANSFER` request and is intended to be received by another server (called `Destination`). The transfer is first sent to the SMIFT Routing Server that, after inspecting it, routes it to the correct Execution Party via a `TRANSFER` forward and replies with a `110` response. The Execution Party then checks if the sender's funds are sufficient and, if so, debits the specified amount to the sender and replies with a `111` response. After no less than 24 hours, the Execution Party credits the transaction to the destination server and replies with a `112` response. Upon receiving a `112` response, the SMIFT Routing Server issues a `CREDIT` forward to the destination server that, in turn, is expected to credit the full amount to the final destination account and reply with a `210` response.

### Execution Party routing
The Execution Party is chosen based on the currency used for a given transfer. Thus, the currency's official issuer is used as Execution Party.