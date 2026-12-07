---
layout: post
title: "Lab 2 – Setting up Unity"
date: 2026-12-07 10:00:00 +0100
categories: lab
---

**Lab Homework 2: Unity setup**

Before building anything for mixed reality, the course asks us to get a working Unity installation and a first scene running. This post documents that setup, and the small IP Paris scene I made to check that everything works.

## Installing the editor

I installed Unity through **Unity Hub**, choosing **Unity 6.3 LTS (6000.3.28f1)** for Windows. The LTS (long-term support) release is the sensible choice for a course that runs over several months: it receives bug fixes without breaking changes.

![Unity Hub, Installations page with Unity 6.3 LTS](/assets/images/unity-hub-install.png)

For now I kept the installation minimal. No extra platform modules are needed to run a scene in the editor, so Android, iOS and the other build targets are left unchecked. When we move to headsets later in the course, the Android Build Support module will be added from this same dialog, since standalone headsets such as the Meta Quest run on Android.

![Module selection for Unity 6000.3.28f1](/assets/images/unity-modules.png)

## Creating the project

I created a new 3D project called **IGD301-Lab** and organised the `Assets` folder from the start:

- `Scenes` for the scene files,
- `Materials` for the colours used in the scene,
- `Scripts` for runtime behaviour,
- `Editor` for tools that only run inside the editor.

## An IP Paris scene

For the bonus, I gave the first scene an IP Paris identity, using the institution's navy and red with a light stone floor.

The scene contains:

- a navy wall with the title **IP PARIS**, a thin red line beneath it, and the subtitle *Télécom Paris · IGD301 Mixed Reality*,
- three cubes in front of the wall, in navy, red and white,
- a directional light angled to give the cubes soft shadows,
- a camera placed at roughly standing eye height, looking slightly down at the wall.

Rather than placing every object by hand, I wrote a small editor script that builds the scene from a menu entry (**IGD301 › Build IP Paris Scene**). It creates the materials, positions the objects and saves the scene, so the whole setup can be rebuilt identically at any time.

![The IP Paris scene in the Unity editor](/assets/images/unity-editor-scene.jpg)

## Adding behaviour

To check that scripts compile and run, the red cube in the middle has a short `Rotator` component that turns it around the vertical axis:

```csharp
using UnityEngine;

public class Rotator : MonoBehaviour
{
    public Vector3 degreesPerSecond = new Vector3(0f, 45f, 0f);

    void Update()
    {
        transform.Rotate(degreesPerSecond * Time.deltaTime, Space.World);
    }
}
```

Multiplying by `Time.deltaTime` keeps the rotation speed the same whatever the frame rate. This matters even more in VR, where headsets run at 72 to 120 frames per second and anything tied to the frame count would move at different speeds on different devices.

In Play mode, the Game view shows the scene through the camera, with the red cube turning:

![The scene in Play mode, seen from the Game view](/assets/images/unity-game-view.jpg)

## What comes next

The editor, the project structure and a first script are now in place. The next step is to add XR support (the XR Plug-in Management and OpenXR packages) so that this same scene can be viewed from inside a headset rather than on a monitor.
