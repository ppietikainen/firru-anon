# Aerleon, with the changes firru needs

firru compiles policy with [Aerleon](https://github.com/aerleon/aerleon). It
needs a few generator fixes that are submitted upstream but not yet in a
release: nftables mixed-family filters render each rule once, an ICMP match
pairs only with its own family's addresses, ICMPv6 is not gated on a new
connection, and the Windows Advanced Firewall target renders a
mixed address family and the header's default action. Until a release carries
them, `aerleon-1.18.0-firru.patch` applies them to the stock 1.18.0 release.
`tests/test_aerleon_upstream.py` pins each fix.

Install the patched Aerleon first, then firru:

```sh
python3 -m venv .venv && . .venv/bin/activate
git clone --branch 1.18.0 --depth 1 https://github.com/aerleon/aerleon.git /tmp/aerleon
git -C /tmp/aerleon apply "$PWD/vendor/aerleon-1.18.0-firru.patch"
pip install /tmp/aerleon
pip install -e '.[test]'
pytest
```

With stock 1.18.0 and no patch, firru installs and the rest of the suite
passes. Six tests fail: the five in `tests/test_aerleon_upstream.py`, each
naming the fix it needs, and `test_synth_compiles.py::test_windows_renders_no_block_rule`,
which needs the Windows default-action fix.
