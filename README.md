# TSDuck with signal quality on Windows

This fork of [TSDuck](https://github.com/tsduck/tsduck) is what [qvntuner](https://github.com/quventv/qvntunerlib), the tuner process of [Quven](https://quven.tv), is built against.

The branch [`quven/signal-quality`](../../tree/quven/signal-quality) adds one change on top of release 3.45-4798. On Windows it reads the signal quality that BDA drivers report and keeps it separate from signal strength and from the signal-to-noise ratio. The Windows and Linux builds of qvntuner are pinned to revision `9c599d7672e22e89954a37295a604e49efea3b52`.

This `about` branch holds only the page you are reading and the licence text.

## Licence

TSDuck is distributed under the BSD 2-Clause licence. The text is in this branch, and our change is offered under the same terms.

## Contact

Write to info@quven.tv about this fork. General TSDuck questions belong to the upstream project.
