# JSON:API Ephemeral extension

This extension provides means to indicate ephemerality of resource objects.

The [JSON:API 1.1 specification](https://jsonapi.org/format/#document-resource-object-identification) indicates that resources objects **MUST** contain an ID member, but the existence of this field may falsly imply the object can be addressed, or that the object persists. 

This extension adds an `ephemeral:ephemeral` boolean member, which should indicate to the client that the resource should not be assumed to be addressable or persistent.

# URI 

This extension has the URI `https://github.com/hrfee-qci/jsonapi-ephemeral-extension`.

# Namespace

This extension uses the namespace `ephemeral`.

# Purpose 

Ephemeral resource objects are those which may only exist within the context of the request or some other short period. Their continued existence, and the ability to refer to them in future, should **NOT** be relied on. 

An example of such a resource is a `user-reports` resource, which might pull data from `users` resource objects as well as related `user-activities` resource objects to produce a statistical report. This object will have been created specifically for the request, and will include ephemeral values that are a product of the request's parameters and the state of the underlying data at the time the request was made. 

In following the JSON:API specification, such an object may be assigned a "vanity" ID, generated as a function of the resource object's members. 

With this extension, the ID may still be generated in the same manner, but setting `ephemeral:ephemeral` to `true` in the object tells the client that the object may not be addressable, either by a potential `filter` query parameter on a list-type route or by a fetch-one type route.

# Resource objects

Resource objects in a response **MAY** include an `ephemeral:ephemeral` member with a boolean value alongside `id` to indicate the ephemerality of a resource object.
