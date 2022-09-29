_**"How Leshan should behave with foreign peers which does not strictly respect specifications."**_

This is a recurrent question that Leshan developers asks itself. Here we will try to explain our current position about this.

## First Idea : Using robustness principle

By the past, when we began to face interoperability issues caused by Non-Compliant Implementations, we started to follow the [**robustness principle**](https://en.wikipedia.org/wiki/Robustness_principle) (also known as **Postel's law**) which could be resume by : _"be conservative in what you send, be liberal in what you accept"_.

This is more or less what we do we Leshan v1.x (targeting LWM2M v1.0.x)

**Why we finally think this is not a good idea ?**
- Hard to decide which "out of specifications behavior" should be accepted and which should not.
- Supporting all corner cases could make the code base bigger and harder to maintain.
- Be not strict with inputs could hide issues.
- As Leshan is open source and pretty popular it is often used as foreign peer when implementing new LWM2M library or LWM2M product and this is better let know developers that they do not strictly respect the specification.
- Supporting non-compliant behavior could force other implementation to support it too.  
- Finally, robustness principle could lead to lack of robustness / security / an interoperability. (see [criticism](https://en.wikipedia.org/wiki/Robustness_principle#Criticism) like [The Harmful Consequences of the Robustness Principle](https://datatracker.ietf.org/doc/html/draft-iab-protocol-maintenance#section-7)) 

## Current Policy : Strict Compliance by default

 Just above, we see that tolerating non-compliance leads to many problems and finally is bad for interoperability. 
 So since Leshan v2.x (targeting LWM2M v1.1.x) development, we aim to be more strict and add more input compliance checks.
 This is a direction and all is not perfect for now, but at least this should guide us for our future choices.

 This should make life easier for new implementation and make life less easy for implementation which does not strictly follow specification and so should encourage them to update/fix their issues.

## Real Life is about dealing with bad foreign peer behavior.

 Of course we understand, that sometime it is needed to deal with some foreign peer which does not strictly specifications. Ideally only at short term waiting that implementations fix and deploy a new version.

 So, we will try to find design Leshan in a way that you could change default behavior to support this "bad behavior". (Not always in an easy way but at least doable)


## Real Life is about dealing with specification ambiguity or "bad design"

 TBD