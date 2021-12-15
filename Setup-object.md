# Setup Object

Setups make it possible to put AUMI Together into a predictable state. Setups are JSON files with the suffix `.aumi` and have URIs beginning with an `aumi:` scheme. Setups an be shared as text over a variety of information channels. Hosted Setups generally are served with http and https.

All the session attributes found in AUMI iOS should be here:
- [[Metadata object]] which encapsulated the object's version, name, description, tags, author
- Instrument Identifier and/or Instrument Source URL
- Tracker Identifier and Tracker parameters
- Timing Parameters
- Layout Parameters (including scale parameters)
- Skin parameters
- Clinical logging Parameters (which may not be initially supported)

Not included are AUMIT server identifiers and authentication information.