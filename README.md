# Digital Dumpster

A web prototype for reporting uncollected waste. A resident can choose a city, describe a location using landmarks, attach a photo and generate a reference number.

**Skills** · HTML · CSS · JavaScript · DOM events · FormData · Fetch API · Browser geolocation

## Preview the interface

From the project directory, run the following command with Python 3.

~~~bash
python -m http.server 8080 --bind 127.0.0.1
~~~

Open [the home page](http://127.0.0.1:8080/) and select **Send an issue**. You can inspect the form without submitting it. Decline the location prompt if you prefer to keep your position private.

## What the prototype does

- [Home page](index.html) introduces the service and links to the reporting flow.
- [Report form](index2.html) collects details, offers a city selector and prepares a submission using the browser's FormData API.
- [About](aboutus.html) and [contact](contact.html) provide additional project information.

**Privacy and deployment** — use synthetic data only. The form references an external Google Apps Script endpoint. Its backend is outside this repository. A reference number is generated locally and does not confirm receipt or collection. Direct email delivery is disabled. Before live use, configure a backend you control, validate uploads and keep service credentials server-side.

## More projects by Lakshman Chillapalli

- [GraphRAG Assistant](https://github.com/Lakshman532/GraphRAG_rrf) · Textbook search and question answering
- [NetScope](https://github.com/Lakshman532/NetScope) · Windows network diagnostics
