# Device Management

Here you can manage particular device.

## First look

As you click on any device you'll get to this page.

[[https://github.com/slntopp/infinimesh-frontend-doc/blob/master/images/device/base.jpg|alt=base]]

**Mark 1** - Refresh device data button.

**Mark 2** - Bulb color shows if device is enabled(green) or disabled(red), acts same at [Device Registry Page](https://github.com/slntopp/infinimesh-frontend-doc/wiki/Devices-Registry-Management-Page)

**Mark 3** - Device name

**Mark 4** - Device ID

**Mark 5** - Enter Edit Mode

## Edit Mode

After clicking on **Edit** button(**Mark 5**), you'll be able to edit device name and tags:

[[https://github.com/slntopp/infinimesh-frontend-doc/blob/master/images/device/edit-mode.jpg|alt=edit_mode]]

## State Card

After scrolling little bit down, you can see the Device State Card. It has two columns: **Reported** and **Desired** state:

[[https://github.com/slntopp/infinimesh-frontend-doc/blob/master/images/device/state-base.jpg|alt=state_base]]

**Mark 1 - Reported** state is the state received from the device.
Here you can see a last report timestamp and "version" - order number(**Marks 3 and 2**)

Same for **Desired**(**Mark 4**) and **Marks 5 and 6** for desired state version and timestamp.

By clicking on **Edit** button(**Mark 7**) - you enter **Desired** state edit mode(JSON editor - **Mark 1** below) - this is the data to be sent to the device.

[[https://github.com/slntopp/infinimesh-frontend-doc/blob/master/images/device/state-edit-mode.jpg|alt=state_edit_mode]]

