# Binder Devtool

The Binder devtool provides a graphical environment automatically populated to test the APIs and verbs available in your binding.

![Demo Binder Devtool](images/demo-verbs.png)

## Native installation

Deploy an `SDK` container: [Overview]({% chapter_link sdk-container-doc.overview %})

Then install the afb-ui-devtools package.

```bash
sudo dnf install afb-ui-devtools
```

## Access Binder Devtool

Once a binding is running, enter `[host]:[port]/devtools/` in
your browser address bar to launch the Binder Devtool UI.

*For example: go to `localhost:30001/devtools/` to see UI Devtool of the helloworld binding running on localhost, on port 30001.*\
*NOTE: Be sure your binding is running first and the port is correct.*\
*NOTE: On Qemu, port forwarding could be used to access the devtool Web UI inside Qemu. See [Qemu section]{% chapter_link boards-virtual-doc.qemu %} for details.*

## Navigation Bar

- **Binder WS Active / Disconnected**: at the top of the UI, a green "Binder WS Active" button means that a binding is currently running in your environment and is accessible for testing and monitoring. In case of disconnection, the button turns to red and the verbs disappear. The UI will automatically attempt to reconnect itself.
- **Debug/Monitoring**: when binding runs on monitoring mode, this will open a new tab to the debug/monitoring interface.

## Apis and verbs

- **General**: provides a selection of verbs sorted by groups with additional information such as status, actions and samples. See [Info verb usage](#info-verb-usage).
- **Advanced**: displays all verbs available by API accessible by the running binding. "Advanced" is the default mode if "General" is not available.

![Demo Binder Devtool](images/demo-ui.gif)

## Testing a verb

Click on a verb to show its testing form. On **General mode**, clicking on some samples or actions, if provided, will directly pre-fill the query input with parameters. It is possible to modify the query before clicking on send. Sending an empty query is possible, however queries have to be formatted in json with "".

## Monitoring

- **Questions**: display the list of calls sent to APIs.
- **Responses**: display the APIs responses to the questions.
- **Events**: displays data sent by the APIs for events subscribed to.

>*Note*: these three boxes are clearable by clicking on the bin icon on their top-left corner.

## Info verb usage

Verbs displayed in "General" mode are based on the running APIs info verb.
