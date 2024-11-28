### Change signature custom messages
* Component: events/message-bus.service.ts
* Inactive in: 9.4.0.0
* Active in: 10.0.0.0
* Link: https://github.com/Xyna-Factory/xyna-yggdrasil/issues/8
* Description: Implement MessageBusObserver and use addCustomMessageSubscription/removeCustomMessageSubscription  with signature (subscription: XoMessage, observer: MessageBusObserver) instead.