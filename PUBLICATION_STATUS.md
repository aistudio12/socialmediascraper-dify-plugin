# Development source status

This repository contains the Dify plugin source. It is not a Dify Marketplace listing or approval. The plugin has not been tested inside a Dify Cloud or Community Edition application. No real paid data request was made.

Preparation passed 35 offline tests on Python3.12.16 and dify-plugin0.11.1, including actual SDK registration and invocation with mocked network calls. Official CLI0.6.15 built a development package; Marketplace Toolkit checks had zero blocking/environment failures and retained five warning categories. These results do not replace real Dify host tests.

Before Marketplace submission, test credential setup, all tools, a workflow and error handling in a real host, declare the minimum Dify host version from that evidence, recheck current live API documentation/pricing and dependency advisories, and build/review the final package.

Paid execution is implemented but disabled by default. The local finite snapshot ledger does not guarantee server billing limits and is not shared across process restarts, workers or customer tools.

Source publication does not constitute independent security certification or testing of live paid API behavior.
