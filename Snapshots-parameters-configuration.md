## Overview

This page describes the implementation for improved snapshot parameter configuration on the MOD Dwarf.  

The goal is to provide more control over which parameters are included in snapshots, making the feature more flexible and practical in real-world use.

In the standard Dwarf, snapshots typically store the state of **all** plugin parameters, instead with this implementation it becomes possible to:

- Select which parameters should be included in a snapshot.  
- Exclude parameters or entire plugins that should remain unchanged across different snapshots.  
- Improve usability during **live performance** or **soundcheck** by giving fine-grained control.  

## User Interface

A new interface has been added to allow configuration of parameters at snapshot level.  

![Snapshot Parameters UI](images/snapshot-ui-placeholder.png)

- Each plugin parameter can be toggled **on/off** for snapshot inclusion.  
- Excluded parameters will not change when switching between snapshots.  

Example Use Cases:

1. **Soundcheck adjustments**  
   - You can leave volume controls outside of snapshots, so changing snapshots won’t affect the gain you’ve set during rehearsal.  

2. **Performance flexibility**  
   - Parameters such as modulation depth or filter cutoff can be snapshot-specific, while global controls like master EQ remain stable.  

## Constructor

At first glance the contructor is clean as always

![Constructor](https://github.com/user-attachments/assets/1d8ea176-46e1-4850-ad21-d9b6760853b8)

But when you hover a plugin you may see an icon that reflect the snapshot configuration of the plugin:

![Constructor (hover)](https://github.com/user-attachments/assets/dd9afccb-6dc9-4948-9be7-b6fb8a36fdf1)

This is useful when you change a parameter from the “stompbox” ui, because you will see that not all the plugin parameters will be included in the snapshot and if you don’t remember which parameter, you can check it on the settings page (the usual gear icon).

This is the icon meaning:

* NO ICON: all plugin parameters will included and be saved / restored from the snapshot
* <img width="28" height="29" alt="Shapshot icon red" src="https://github.com/user-attachments/assets/0e59a367-bdcd-4255-bc09-1e23f04ed773" />: some parameters are excluded
* <img width="28" height="27" alt="Shapshot icon gray" src="https://github.com/user-attachments/assets/b1a32046-fdc4-4e2d-9f77-ba3e3d8c6e8e" />: the entire plugin will is excluded

## Configuring Snapshot bindings on the settings view

![Settings](https://github.com/user-attachments/assets/638294ee-7b7e-4dd0-8f32-84c980685069)

On this dialog you see the plugin icon like on the constructor, by clicking it you will bind/unbind all parameters to snapshots.

For every parameter, you also have a snapshot icon that can be use to just bind/unbind that specific parameter.

After changing any bindings you need to save the pedalboard

## Performance view

In the performance view you will see, but you can’t edit, all the parameters bindings:

<img width="1058" height="902" alt="Performance view - Snapshot" src="https://github.com/user-attachments/assets/133caf76-8bbe-45f8-9427-1e9f4de37902" />

## Final considerations

It wasn’t easy to come with this UI, because there is the risk to over-clutter the entire experience, from my point of view this is the best compromise I can think of.

Comments are welcome as always.
