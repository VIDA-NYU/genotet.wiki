You can launch Genotet with testing views configured in test.js.
Simply modify the following function _createTestViews_ to specify the default testing views that will be shown at the startup of Genotet (or when Test Preset is clicked in Preset Layout).

```js
function createTestViews() {
  // You can add your test views here to define the action for "Test Preset" button
  // The views defined here will be launched when the system starts
  createView("Chart", "chart").load();
  createView("Network", "network").load();
  createView("Genome Browser", "binding").load();

  /*
   * the following code create a network and load some data
   */
  /*
  var netview = createView("Network1", "network");
  netview.load({
    network: "th17",
    genesRegex: "^BATF$|^RORC$|^STAT3$|^FOSL2$|^MAF$|^IRF4$"
  });
  */
}
```