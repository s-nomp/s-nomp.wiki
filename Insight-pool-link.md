For now, you need to update the transactions.js file found in node-stratum-pool (node-modules/stratum-pool/lib/transactions.js) and replace the hex found in `tx.addInput` with your own. You then need to let the various insight api maintainers know about your pool so pool so they can add you to their configs -- allowing your pool to appear on the explorer.

https://github.com/z-nomp/node-stratum-pool/blob/master/lib/transactions.js#L70

In the future, we plan to make this configurable as modifying a file in node-modules isn't desirable.