# MehZ Solution quote service

Order pricing for MehZ Solution service packages: a subtotal in integer cents and a
percentage discount that rounds the payable amount down to whole cents.

Changes to this repository arrive as pull requests from
[SynqHarbor AI](https://synqharbor.zahidul-islam.com/): each change is written by an AI
agent, tested in an isolated sandbox against protected cases, reviewed, and approved by
both the client and the developer before the pull request is opened.

- `store/pricing.py`: `quote(value)` returns `subtotal_cents` and `total_cents`.
- `store/discounts.py`: `apply_discount(cents, percent)`.

Standard library only. Python 3.12.
