# HORK 1.0 (71)

## Inventory
Total designs now counts each design with stock on hand once. Selling the last piece removes the design from the total immediately, even if its record stays in Inventory. Restocking adds it back automatically.

## Payment corrections
Edit payment now accepts a payment date earlier than the invoice date. The invoice stays unchanged and the original payment remains in the correction history. Future dates are still blocked.

Update all Macs sharing the same records before saving an earlier payment date. Older versions can reject those records when reopening them.
