Note

POSIX package consists of three parts: ndn-lite, ndn-iot-controller and posix adaptations & examples.

**ndn-lite**

* [x] Unifying the behavior when encode/decode KeyID
* [ ] Change key storage to support per service per certificate
* [ ] Implement content store
* [ ] Log error messages from forwarder
* [ ] Changable freshness period in data publishing. (Note: experience shows too short freshness period will cause the repo insertion failure)

**ndn-iot-controller**

* [x] Using signature info to help access control
* [ ] Change to per service per certificate
* [ ] Check whether the device has already bootstrapped
* [ ] Verify the signature:pre_installed_ecc_key
* [ ] Asking which `room` instead of `livingroom` by default
* [ ] Publish certificate to the repo

**posix adaptations & examples**
* [ ] Clean and update examples
* [ ] Upgrade the tests to the new version

**general**
* [ ] Need Pub/Sub APIs written in python-ndn 