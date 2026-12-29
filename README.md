# Connect Ignition to Fuuz: course files

The files you need for the labs of **Connect Ignition to Fuuz**, a hands-on course in the Fuuz LMS. Ignition runs the site. Fuuz runs the operational apps across every site. The course links the two: live tag values in Fuuz, Fuuz data on Ignition screens, and control over what each site can see.

- **Course files:** download the [course files zip](https://github.com/Fuuz-Deployment/connect-ignition-to-fuuz/releases/latest/download/connect-ignition-to-fuuz-course-files.zip), unpack it, and keep it at hand. Each lesson names the file it uses.
- **Starter package:** install it from the [Fuuz Marketplace](https://marketplace.fuuz.com/apps/connect-ignition-to-fuuz). The zip has a copy.
- **Fuuz module for Ignition:** open [Fuuz and Ignition](https://www.fuuz.com/platform/ignition) and choose **Get the Ignition module**.

**Only want the finished line running?** Follow the [setup guide](SETUP-GUIDE.md). It takes you from an empty Fuuz app to a packaging line with four simulated machines.

## What's inside

### part-1: for any Fuuz app

| File | What it is | Used in |
|---|---|---|
| `filler-tags.json` | Ignition tags for one machine, a bottle filler | Module 3 |
| `training-project.zip` | An Ignition Perspective project with one screen for that machine | Module 3 |
| `Connect Ignition to Fuuz Starter@1.4.0.fuuz` | A Fuuz package: two data models, two flows, one screen and two example orders | Module 5 |
| `subscriptions.graphql` | The six tag subscriptions for the starter package | Module 5 |
| `training-project-module-7.zip` | The Ignition project with module 7 finished, to compare with yours | Module 7 |

### part-2: a packaging line and a manufacturing execution system (MES)

| File | What it is | Used in |
|---|---|---|
| `line1-tags.json` | Ignition tags for the line's four machines | Module 11 |
| `line1-mes-tags.json` | Tags that hold the MES's answers for the line's screens | Module 11 |
| `line1-project.zip` | The line's Perspective project | Module 11 |
| `MES Developer Course Ignition Add-on@1.2.0.fuuz` | A Fuuz package: flows that connect the line to the MES through Ignition, and seven screens that show the line in Fuuz | Modules 11 and 12 |
| `subscriptions.graphql` | The 27 tag subscriptions that feed the MES | Module 11 |
| `screen-subscriptions.graphql` | The 33 tag subscriptions for the line's screens in Fuuz | Module 12 |

Both folders have a `subscriptions.graphql`. Use the one from the part you're in.

## Requirements

- Ignition 8.3 or later, with Perspective, the Designer and administrator access. Trial mode works for the course.
- The Fuuz module for Ignition, and the Ignition driver on your Fuuz Device Gateway. Module 3 installs both.
- A Fuuz environment you can build in, on version 2026.12 or later, cloud or on-premise. Use a training or sandbox application.
- Fuuz Kojo, which supplies the simulated machines. It is part of the Factory Simulation Suite on the Fuuz Marketplace.
- For part 2: a Fuuz app with the finished MES Developer Course. Either you built it in that course's labs, or you install its packages in a new, empty app, in this order: `MES Developer Course` (also on the Fuuz Marketplace), `MES Developer Course Solution`, `MES Developer Course Andon Add-on`. The [MES course's setup guide](https://github.com/Fuuz-Deployment/fuuz-mes-developer-course/blob/main/GETTING-STARTED.md) shows how, in steps 1 to 3 and 7.

**The starter package here has no MES in it.** It holds only the examples for part 1. The MES comes from the MES Developer Course's own packages.

## Install

The course walks you through every step. In short:

1. **Tags:** in the Ignition Designer's Tag Browser, choose the `default` provider and import the `.json` file.
2. **Ignition projects:** import the project `.zip` on the Ignition gateway as it is. Don't unpack it.
3. **Fuuz packages:** in your Fuuz app, open **System > Configuration > Package Management > Fuuz Packages**, choose **Manual Installation**, and drop the `.fuuz` file under **Install From File**.
4. **Subscriptions:** replace the placeholders in the `.graphql` file with your own ids, then run it once in the API Explorer.

## Upgrade

A newer package replaces its flows. For the starter package, select the tag subscriptions again in the edge flow, then save and deploy it. For the Ignition add-on, follow **Updating the add-on** in the [setup guide](SETUP-GUIDE.md#everyday-use).

## Support

Questions go to the Fuuz Community, or to sales@fuuz.com.

Ignition is a trademark of Inductive Automation. This course is made by Fuuz.
