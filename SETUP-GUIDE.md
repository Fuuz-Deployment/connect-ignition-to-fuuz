# Set up a packaging line with Ignition and Fuuz

This guide takes you from nothing to a working packaging line: four simulated machines, Ignition as the SCADA system, and a manufacturing execution system (MES) in Fuuz. Use it for a demo, a test system or your own practice.

Want to learn how each piece works? Take the course **Connect Ignition to Fuuz** in Fuuz Academy. This guide uses the same files, and follows the same steps as modules 3, 5, 11 and 12.

## What you will have

| Piece | What it does |
|---|---|
| **Kojo** | Simulates a filler (M1), a capper (M2), a case packer (M3) and a checkweigher (M4) |
| **Ignition** | Reads the machines, brings them to one standard, and shows the operator's screens |
| **Fuuz module for Ignition** | Links Ignition to your Fuuz gateway |
| **Fuuz Device Gateway** | Connects the site to your Fuuz app |
| **The MES app in Fuuz** | Tracks states, counts, orders and calls for help |
| **The Line 1 screens in Fuuz** | Show the line live from Ignition, and send a speed target and a message to the operator |

States, counts and faults go from the machines to the MES. Orders and light colors go back.

## Before you start

You need:

- A computer that can run Kojo and Docker, with administrator rights.
- **Ignition 8.3 or later**, with Perspective, the Designer and administrator access. Trial mode works.
- **A new, empty Fuuz app**, and a user who may install packages, edit data flows and create access policies.
- **The course files:** download the [course files zip](https://github.com/Fuuz-Deployment/connect-ignition-to-fuuz/releases/latest/download/connect-ignition-to-fuuz-course-files.zip) and unpack it. This guide uses the folder `part-2`. Leave `line1-project.zip` packed.
- **The Fuuz module for Ignition:** open [Fuuz and Ignition](https://www.fuuz.com/platform/ignition) and choose **Get the Ignition module**. The file is `FuuzDriver.modl`.

The easiest setup has Kojo, the Fuuz gateway and Ignition on **one computer**. The case packer's address works only on the computer that runs Kojo.

### Write these down

Fill in the last column as you go.

| What | Where you get it | Yours |
|---|---|---|
| Kojo's address, as seen from Ignition | [Addresses](#addresses) | |
| Fuuz gateway's address and port, as seen from Ignition | [Addresses](#addresses) | |
| Fuuz gateway user's id | Step 1 | |
| Ignition device id | Step 4 | |
| Gateway id | Step 4 | |
| Gateway device id | Step 4 | |

### Addresses

"As seen from Ignition" matters. In Docker, `localhost` means Ignition's own container, not your computer.

| Where Ignition runs | Kojo's address | Fuuz gateway |
|---|---|---|
| In Docker Desktop, on the same computer | `host.docker.internal` | `sims-gateway`, port `5990`, once Ignition's container is on the network `plant-floor` |
| Directly on the same computer | `localhost` | `localhost`, port `5990` |

If you installed the Fuuz gateway on Windows without Docker, its port is `5500`.

To put Ignition's container on that network:

```
docker network connect plant-floor <your Ignition container>
```

If Docker can't find `plant-floor`, run `docker network ls` and use the name that ends in `plant-floor`.

## Step 1: Set up Kojo, the Fuuz gateway and the MES app

Follow the MES Developer Course's [setup guide](https://github.com/Fuuz-Deployment/fuuz-mes-developer-course/blob/main/GETTING-STARTED.md), then come back here:

1. Do its **steps 1 to 4**: your Fuuz app, the course package, Kojo with its simulators, and the gateway. Of the simulators, this guide uses the **Food plant (OPC UA)** and the **ControlLogix**. Give the ControlLogix its addresses, as that guide shows.
2. Do its **step 7**: install the **Solution** package, then the **Andon Add-on**. You can skip the part about edge flows. In this setup, Ignition does that work.
3. Do its section **Give the gateway access**. Write down the gateway user's id.

**Check:**

- [ ] Both simulators say **Running** in Kojo.
- [ ] **Device Gateways** in Fuuz shows your gateway online.
- [ ] M1's control panel opens at `/mesDevCourse/controlPanel/M1` in your Fuuz app.

## Step 2: Connect the machines to Ignition

1. In Ignition, add an OPC UA connection for M1, M2 and M4:
   1. Open **Connections → OPC → Connections** and click **Create OPC Connection**.
   2. Choose **OPC UA Connection** and click **Next**.
   3. As the **Endpoint URL**, enter `opc.tcp://<Kojo's address>:4841/UA/FoodPlant`, and click **Next**.
   4. Ignition finds one server, then one endpoint with **Security Policy** and **Security Mode** `None`. Both are already chosen, so click **Next** on each page.
   5. If Ignition asks **Trust Certificate?**, choose **No** and click **Next**. This connection uses no security, so it doesn't need the certificate.
   6. On **Confirm Settings**, click **Next**.
   7. Enter the **Name** `Kojo Food Plant`, and change the **Authentication Type** from **Username** to **Anonymous**.
   8. Click **Create OPC Connection**. Its status changes to **Connected**.

2. Add a device connection for M3:
   1. Open **Connections → Devices → Connections** and click **Create Device Connection**.
   2. Choose **Allen-Bradley Logix Driver** and click **Next**. Don't choose **Allen-Bradley ControlLogix (Legacy)**: it's for controllers with older firmware, and this one is newer.
   3. Enter these settings, and keep the rest as it is:

      | Setting | Value |
      |---|---|
      | **Name** | `M3_ControlLogix` |
      | **Hostname** | `198.18.0.31` |
      | **Port** | `44818` |
      | **Slot Number** | `0` |

   4. Click **Create Device Connection**. Its status changes to **Connected**.

   The tags look for these two names, so spell them exactly this way.

3. Import the project: open **Platform → System → Projects** and click **Import Project**. Click **Choose File...** and pick `line1-project.zip`, enter `line1` as the **Project Name**, and click **Import**.
4. Open the project in the Designer. If you don't have the Designer yet, get it from **Home → Designer → Download**.
5. In the **Tag Browser**, choose the `default` provider, open **More Options** (the three dots) and choose **Import Tags → Direct**. Click **Yes** when asked whether to import to the root. Pick `line1-tags.json`, leave **Collision Policy** at **Abort**, and click **Open**. Import `line1-mes-tags.json` in the same way.
6. Open `http://<Ignition address>:<port>/data/perspective/client/line1`.

**Check:** the line overview shows four machines, and their counts go up while they run.

## Step 3: Link Ignition to Fuuz

1. On the **Fuuz gateway's** page, open **Device Drivers** from the menu on the left. Tick **ignition** and click the download button above the list. The driver is ready when it has an **Installed Version**. Do this first, so the gateway can create the device when Ignition connects.
2. In **Ignition**, open **Platform → System → Modules** and click **Install or Upgrade Module**. Choose `FuuzDriver.modl` and click **Install Module**. Ignition shows the module's certificate, from **MFGx, LLC**: tick **I accept the module certificate** and click **Accept Certificate**. The module's status says **Pending Restart**, so restart Ignition.
3. Open **Connections → Fuuz → Gateway Configurations**. Click **Add Manually**. Enter the Fuuz gateway's address under **IP Address** (a name such as `sims-gateway` works there too) and its **Port**, and click **Add Connection**.
4. Click **Save**.

**Check:** the dot next to the connection is green.

## Step 4: Find your ids

Run these in the Fuuz API Explorer.

1. Find the Ignition device. Use your own Ignition system name:

   ```graphql
   query {
     device(where: { name: { _eq: "<your Ignition system name>" } }, first: 1) {
       edges { node { id name } }
     }
   }
   ```

   The `id` is your **Ignition device id**.

2. Find the record that joins the device to your gateway:

   ```graphql
   query {
     deviceGatewayDevice(where: { deviceId: { _eq: "<your Ignition device id>" } }, first: 5) {
       edges { node { id deviceGatewayId } }
     }
   }
   ```

   The `id` is your **gateway device id**. The `deviceGatewayId` is your **gateway id**.

## Step 5: Send machine data to the MES

1. In Fuuz, install the [MES Developer Course Ignition Add-on](https://marketplace.fuuz.com/apps/mes-developer-course-ignition-add-on) from the Fuuz Marketplace. It adds seven flows and seven screens:

   | Flow | What it does |
   |---|---|
   | **Ignition 01 - Standard Signals From Ignition** | Sends states, counts and faults to the MES. Installs switched off |
   | **Ignition 02 - Order Download Through Ignition** | Writes a loaded order to the machine |
   | **Ignition 03 - Andon Light Through Ignition** | Sets the machine's light |
   | **Ignition 04 to 07** | Serve the Line 1 screens in Fuuz. You set them up in step 8 |

2. Open `subscriptions.graphql` from the folder `part-2` in a text editor. Replace every `YOUR_GATEWAY_DEVICE_ID` and `YOUR_GATEWAY_ID` with your own ids. Paste the result into the API Explorer and run it **once**.

   **Check:** the answer lists 27 subscriptions.

3. Open **Ignition 01** in the flow designer. Each Device Subscription node has a note with the name of its subscription. Select that subscription in each node.
4. Save and deploy the flow.
5. Switch **off** the flows **Edge 01**, **Edge 02** and **Edge 03**.
6. Switch **on** **Ignition 01**.

**Only one route may be on at a time.** With Ignition 01 and the Edge flows on together, the MES gets every signal twice.

Your gateway picks up new subscriptions at its next sync, within 15 minutes.

**Check:** run this twice, about 10 seconds apart. Every machine has a `GOOD_COUNT`, and it goes up:

```graphql
query { edgeMachine(first: 10) { edges { node { id edgeState } } } }
```

Don't judge by the states in the MES yet. The course package comes with sample history, so each machine shows a state before the first real one arrives.

## Step 6: Send orders and lights to the machines

Fuuz chooses who writes to a machine from its **device links**. The add-on writes to a machine that has a link to Ignition and no primary link.

1. See which links M1 and M2 have now:

   ```graphql
   query {
     workunitDevice(where: { workunitId: { _in: ["M1", "M2"] } }, first: 20) {
       edges { node { id workunitId deviceId primary } }
     }
   }
   ```

2. If a link has `primary: true`, write down its `id`. You need it to go back later. Then clear it:

   ```graphql
   mutation {
     updateWorkunitDevice(payload: [
       { where: { id: "<id of the primary link>" }, update: { primary: false } }
     ]) { id primary }
   }
   ```

   Do this for each primary link. If the list is empty, or no link is primary, go on.

3. Link M1 and M2 to Ignition:

   ```graphql
   mutation {
     createWorkunitDevice(payload: [
       { create: { id: "M1-ignition", workunitId: "M1", deviceId: "<your Ignition device id>", primary: false } }
       { create: { id: "M2-ignition", workunitId: "M2", deviceId: "<your Ignition device id>", primary: false } }
     ]) { id }
   }
   ```

**Check:** the query from step 1 now shows a link to Ignition for M1 and M2, and `primary: false` on every line.

M3 and M4 take no orders, so they need no link.

## Step 7: Give Ignition's screens access to the MES

The line's Perspective project also has screens that show MES data: open orders, the current shift and a call for help. They ask Fuuz as your **gateway user**, so that user needs access to the data they show.

| Access | Data models |
|---|---|
| Read | EdgeMachine, OeeShiftResult, AndonCall, AndonReason, Workunit, State, WorkunitStateHistory, ProductionSetupOutput, WorkOrderProcessDistribution, WorkOrderProcess, WorkOrder, Product, ProductionHistory, Schedule, ScheduleEvent, Setting |
| Create | AndonCall |

Step 1 already gave access to EdgeMachine and OeeShiftResult. This policy adds the rest. Put your gateway user's id (step 1) in place of `GATEWAY_USER_ID`, and run it once in the API Explorer. You need administrator access to the app.

```graphql
mutation {
  createAccessControlPolicy(payload: [{ create: {
    id: "ignitionTrainingMesScreens"
    name: "Ignition Training: MES screens"
    description: "Lets Ignition's MES screens read orders, shifts and calls, and raise a call for help."
    policy: { statements: [
      { effect: "allow", actions: ["graphql:query"], resources: [
          "graphql:mesDevCourse:mesDevCourseAndon:*"
          "graphql:resourceManagement:resources:andonReason", "graphql:resourceManagement:resources:andonReason:*", "graphql:resourceManagement:resources:AndonReason:*"
          "graphql:productionManagement:manufacturing:workunit", "graphql:productionManagement:manufacturing:workunit:*", "graphql:productionManagement:manufacturing:Workunit:*"
          "graphql:productionManagement:manufacturing:productionHistory", "graphql:productionManagement:manufacturing:productionHistory:*", "graphql:productionManagement:manufacturing:ProductionHistory:*"
          "graphql:resourceManagement:workunits:state", "graphql:resourceManagement:workunits:state:*", "graphql:resourceManagement:workunits:State:*"
          "graphql:resourceManagement:workunits:workunitStateHistory", "graphql:resourceManagement:workunits:workunitStateHistory:*", "graphql:resourceManagement:workunits:WorkunitStateHistory:*"
          "graphql:shopFloorExecution:controlPanels:productionSetupOutput", "graphql:shopFloorExecution:controlPanels:productionSetupOutput:*", "graphql:shopFloorExecution:controlPanels:ProductionSetupOutput:*"
          "graphql:productionManagement:workOrderManagement:workOrder", "graphql:productionManagement:workOrderManagement:workOrder:*", "graphql:productionManagement:workOrderManagement:WorkOrder:*"
          "graphql:productionManagement:workOrderManagement:workOrderProcess", "graphql:productionManagement:workOrderManagement:workOrderProcess:*", "graphql:productionManagement:workOrderManagement:WorkOrderProcess:*"
          "graphql:productionManagement:workOrderManagement:workOrderProcessDistribution", "graphql:productionManagement:workOrderManagement:workOrderProcessDistribution:*", "graphql:productionManagement:workOrderManagement:WorkOrderProcessDistribution:*"
          "graphql:productionManagement:productDataManagement:product", "graphql:productionManagement:productDataManagement:product:*", "graphql:productionManagement:productDataManagement:Product:*"
          "graphql:system:scheduling:schedule", "graphql:system:scheduling:schedule:*", "graphql:system:scheduling:Schedule:*"
          "graphql:system:scheduling:scheduleEvent", "graphql:system:scheduling:scheduleEvent:*", "graphql:system:scheduling:ScheduleEvent:*"
          "graphql:system:configuration:setting", "graphql:system:configuration:setting:*", "graphql:system:configuration:Setting:*"
        ], rules: [] }
      { effect: "allow", actions: ["graphql:create", "graphql:mutate"], resources: ["graphql:mesDevCourse:mesDevCourseAndon:*"], rules: [] }
    ] }
  } }]) { id }
  createUserAccessControlPolicy(payload: [{ create: {
    id: "ignitionTrainingMesScreens", userId: "GATEWAY_USER_ID", accessControlPolicyId: "ignitionTrainingMesScreens"
  } }]) { id }
}
```

Fuuz checks both the record and each of its fields, so every data model is listed with and without `:*`. Module 8 of the course, **Who can see what**, shows how policies work. A change can take up to 15 minutes to arrive.

**Check:** the **MES connection** screen in Ignition says "Connected".

You can skip this step if you only need the machine screens. States, counts, orders and lights work without it.

## Step 8: Show the line in Fuuz

The add-on has seven screens that show the line in Fuuz, live from Ignition's tags:

| Screen | What it shows |
|---|---|
| **Line 1 Overview** | All four machines, and the active alarms |
| **Line 1 Machine** | One machine in detail, and a form that sends a speed target and a message to its operator |
| **Line 1 Alarms** | What needs attention now, and why each machine last stopped |
| **Line 1 Shift** | The current shift so far, from the MES |
| **Line 1 Work Orders** | What runs, what comes next, and the order each machine received |
| **Line 1 Call For Help** | Calls for help, with the stack lights |
| **Ignition Connection** | Whether values arrive, and what Ignition and the MES each know |

They find Ignition through the device links from step 6.

1. Open `screen-subscriptions.graphql` from the folder `part-2`. Replace every `YOUR_GATEWAY_DEVICE_ID` with your own id, and run it **once** in the API Explorer.

   **Check:** the answer lists 33 subscriptions.

2. Open **Ignition 04 - Live Line 1 Values** in the flow designer and select the node **Line 1 Tags**. Under **Configuration**:
   1. Choose your Ignition device as the **Device**. The driver fields fill in by themselves.
   2. Choose your gateway as the **Device Gateway**.
   3. Leave **Device Subscription** at `#`. It means every subscription of that device. If you clear it, you can't choose it again: close the flow without saving and open it again.
3. Save and deploy.
4. In the Fuuz menu, open **MES Developer Course → MES Developer Course Ignition → Line 1 Overview**.

Your gateway picks up the new subscriptions at its next sync, within 15 minutes.

**Check:** the four machines show the same states and counts as Ignition's line overview, and the numbers keep moving for more than a minute.

## Check the whole line

- [ ] **State:** in Kojo, raise an infeed jam on the filler. The MES shows the stop and its reason within about 15 seconds. Clear the alarm. The filler stays held until someone starts it again: in Kojo, open **Tags**, and write `5` (unhold) to `Filler_CommandRequest`. The MES shows it running.
- [ ] **Order:** in the MES, release a small order for M1. Sign in on M1's control panel and start the run. In Ignition's Tag Browser, `demo/plant1/line1/m1/Order/Number` shows the order, and `Mes/OrderAck` turns true.
- [ ] **Counts:** the order's good count in the MES goes up with the filler's. The MES runs a few seconds behind.
- [ ] **Light:** call for help on M1's control panel. The tag `demo/plant1/line1/m1/Mes/AndonLight` shows a color. Resolve the call, and it goes to `OFF`.
- [ ] **Fuuz to Ignition:** on **Line 1 Machine** in Fuuz, choose M1 and send a speed target of `310` with a short message. Both appear in Ignition under `demo/plant1/line1/m1/FromFuuz`. The machine's speed doesn't change: the operator decides.
- [ ] **End:** end the run on the control panel. The MES shows no order on M1. In Ignition, `Order/Number` keeps the last order's number until the next one arrives.

## Everyday use

**Starting up.** Start the simulators in Kojo: they don't start by themselves after a restart. On macOS and Linux, give the ControlLogix its addresses again after the computer restarts. Then check the green dot, and watch one count move on each machine.

**Ignition's trial.** Without a license, Ignition stops after 2 hours. Sign in to Ignition and reset the trial to carry on. Use a license for anything people depend on.

**Units and orders.** The MES books units to an order only while one is loaded on the machine.

**Updating the add-on from 1.1.0 to 1.2.0.** The new version brings the Fuuz screens. It replaces the flows, so bring your own choices back:

1. Install the new version. Import the new `line1-tags.json` in the Designer with **Collision Policy** at **Overwrite**, and import `line1-project.zip` again over the project `line1`. If you changed the tags or the project yourself, keep a copy first.
2. Open the data flow **Ignition 01** and its **Versions** tab. Tick the version in which you selected the 27 subscriptions, click the deploy button and confirm twice. That version works the same as the new one.
3. Check that Ignition 01 is on, and Edge 01, 02 and 03 are off.
4. Do [step 8](#step-8-show-the-line-in-fuuz).

## Keep it safe

- **Use a trusted network.** The link between Ignition and the Fuuz gateway is unencrypted and doesn't check who is calling.
- **Give the gateway user only what it needs.** Everything Ignition asks of Fuuz runs with that user's access.
- **Run one Fuuz gateway per gateway user.** When you move a gateway to another computer, stop the old one and make sure it doesn't start again.

## Stuck?

Follow the value from the machine to the MES, and stop at the first point that's wrong.

| What you see | Look here |
|---|---|
| M1, M2 and M4 have no values in Ignition | Is the Food plant simulator running? Is the OPC UA connection named `Kojo Food Plant`, and connected? |
| Ignition finds the OPC UA server, but can't connect to it | The server may give a name that Ignition can't reach. In the connection's settings, enter Kojo's address as the **Host Override** |
| M3 has no values in Ignition | Is the ControlLogix simulator running? Is the device named `M3_ControlLogix`? Is Ignition on the computer that runs Kojo? |
| The dot is red | Can Ignition reach the Fuuz gateway's address and port? See [Addresses](#addresses) |
| The dot is green, but Fuuz has no Ignition device | Is the Ignition driver installed on the Fuuz gateway? |
| No machine changes in the MES | Is Ignition 01 on, deployed and assigned to your gateway? Does every node have its subscription? Does the gateway user have access (step 1)? |
| One value stays behind while the others move | Does its node in Ignition 01 have its subscription selected? |
| Counts go up twice as fast as the machine's | Is Edge 01, 02 or 03 still on? |
| The subscription request says a record already exists | It ran before. Keep the records you have |
| An order doesn't reach the machine | Does M1 or M2 still have a primary link (step 6)? Look at the log of Ignition 02 |
| The light doesn't change | Does the reason for the call have a color and a priority? Look at the log of Ignition 03 |
| The Fuuz screens show "No data" from the start | Are M1 and M2 linked to Ignition (step 6)? Is the dot green? |
| The Fuuz screens show values, then "No data" | Does the node **Line 1 Tags** in Ignition 04 have your device, your gateway and `#`, and is that version deployed (step 8)? Have 15 minutes passed since you ran the subscriptions? |
| Some requests from Fuuz get no answer, and the same request works a moment later | Is a second Fuuz gateway running somewhere, signed in as the same gateway user? Keep one running |
| The **MES connection** screen says "Not answering" | Is the dot green? Does the gateway user have the access in step 7? |
| Everything in Ignition stopped at once | Is Ignition's trial over? |

## Go back to the direct route

The MES course can also read the machines directly, without Ignition. This needs the edge flows and device links from that course's labs. If you never set those up, there is nothing to go back to.

1. Switch **off** Ignition 01.
2. Switch **on** Edge 01, Edge 02 and Edge 03.
3. Make each original link primary again, with the ids you wrote down in step 6:

   ```graphql
   mutation {
     updateWorkunitDevice(payload: [
       { where: { id: "<id of the original link>" }, update: { primary: true } }
     ]) { id primary }
   }
   ```

**Check:** all four machines still show their state in the MES, and their counts go up.

## Get help

Ask in the Fuuz Community, or write to sales@fuuz.com.

Ignition is a trademark of Inductive Automation. This guide is made by Fuuz.
