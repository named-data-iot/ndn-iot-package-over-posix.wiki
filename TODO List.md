Note

POSIX package consists of three parts: ndn-lite, ndn-iot-controller and posix adaptations & examples.

**ndn-lite**

* [x] Unifying the behavior when encode/decode KeyID
* [x] User-defined freshness period in data publishing
* [x] Upgrade key storage to support per service per certificate
* [ ] Update documentation
* [ ] Implement content store

**ndn-iot-controller**

* [x] Using signature info to help access control
* [x] Check whether the device has already bootstrapped
* [x] Upgrade to per service per certificate
* [ ] Verify the signature:pre_installed_ecc_key
* [ ] Asking which `room` instead of `livingroom` by default
* [ ] Publish certificate to the repo

**posix adaptations & examples**
* [ ] Clean and update examples
* [ ] Upgrade the tests to the new version

**general**
* [ ] Need Pub/Sub APIs written in python-ndn 