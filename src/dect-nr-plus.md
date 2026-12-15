# DECT NR+

- Frequency: 1920–1930 MHz
  - aka, `ETSI band 9`

## Early Stages

There are commercial integrations around the standard, but not many OSS
projects in this space (yet).

If you want to experiment here, it's
[worth reaching out on the mailing list][mailing-list].

## History

Remember cordless phones? The ones you'd plug into your landline, and you could
walk around the house with? Some early ones used analog radios at 46/49 MHz.
Later models used bands like 900 MHz and 2.4 GHz.

[DECT][dect], a digital cordless phone standard, arrived in Europe in the
early 1990s. It reached North America as DECT 6.0 in 2005, using the 1.9 GHz
[Unlicensed Personal Communications Services (UPCS)][upcs] band. In the U.S.,
the FCC had allocated that spectrum for UPCS in 1993.

<!-- rumdl-disable-next-line MD033 -->
<div style="text-align: center">

![Radio Shack ad for the Duofone ET-416 cordless phone][cordless-phone-ad]

</div>

## Evolution

While most people moved over to cellular phones in house, DECT has continued
to evolve, and most recently, into a Mesh standard with 5G adoption under
[ITU M.2150][imt].

DECT NR+ is the name used for **DECT-2020 New Radio** ([ETSI TS 103 636][radio]).

## How the mesh works

Unfortunately, however you want it to currently. Applications here seem
to be few and far between still.

NR+ has its own addressing and routing, and implementations can also
carry IPv6 traffic when using the [ETSI TS 103 636-1][overview] (aka,
**non-cellular 5g standard**) setup.

If this is an Internet Protocol mode or not, is **subject to implementation
decision**.

## Hardware

As far as I know, the only two consumer level dev kits for DECT NR+:

- Nordic
  - [nRF9151][nrf9151]
    - [Nordic Thingy:91 X][thingy-91-x]
      - Kind of expensive (~$100), but is also a full cellular device and comes
        with SIM cards preloaded with data.
    - Nordic offers other, more expensive, dev kits as well.
    - [Makerdiary nRF9151 Connect Kit][makerdiary]
      - Cheaper (~$50), but easier to get.
  - [nRF9131][nrf9131]
    - Discontinued.
- [LM10xx][lm10xx]
  - They appear to be a startup so I expect hardware will be tough to come by
    for awhile.

## Resources

- [IEEE: What to Expect When Using DECT NR+][ieee-article]
- [A guide to DECT NR+ – why the world needs a non-cellular 5G wireless
  protocol][electronics-weekly]
- [Wirepas 5G Mesh][wirepas] is one example of a mesh stack for these boards.
- [DECT-2020 New Radio for massive machine-type communications][paper], an
  IEEE Communications Magazine article with an open copy at Tampere University

[mailing-list]: https://groups.io/g/tehachapi-hams
[dect]: https://en.wikipedia.org/wiki/DECT
[cordless-phone-ad]: images/og-dect.jpg
[upcs]: https://en.wikipedia.org/wiki/Unlicensed_Personal_Communications_Services
[imt]: https://www.itu.int/rec/R-REC-M.2150/en
[radio]: https://www.etsi.org/deliver/etsi_ts/103600_103699/10363602/01.05.01_60/ts_10363602v010501p.pdf
[overview]: https://www.etsi.org/deliver/etsi_ts/103600_103699/10363601/01.06.01_60/ts_10363601v010601p.pdf
[nrf9151]: https://www.nordicsemi.com/Products/nRF9151
[thingy-91-x]: https://www.nordicsemi.com/Products/Development-hardware/Nordic-Thingy-91-X
[makerdiary]: https://makerdiary.com/products/nrf9151-connectkit
[nrf9131]: https://www.nordicsemi.com/Products/nRF9131
[lm10xx]: https://www.lm-semi.com/lm10xx-series-system-on-chip/
[ieee-article]: https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11303302
[electronics-weekly]: https://www.electronicsweekly.com/news/products/rf-microwave-optoelectronics/a-guide-to-dect-nr-why-the-world-needs-a-non-cellular-5g-wireless-protocol-2023-05/
[wirepas]: https://developer.wirepas.com/support/solutions/articles/77000560717-your-first-wirepas-5g-mesh-network
[paper]: https://researchportal.tuni.fi/en/publications/dect-2020-new-radio-the-next-step-toward-5g-massive-machine-type-/
