---
name: on-device-ai-iot-companions
description: Architect an Android companion that runs a compact local model, streams voice, manages device state, and communicates with an ESP32 peripheral over BLE or WebSocket.
metadata:
  author: Bayazid Habib Siddikee
  category: Mobile AI / IoT
  source_projects: "Tools: Kotlin, Jetpack Compose, llama.cpp/JNI, GGUF, Android TTS, BLE, WebSocket, ESP32-S3. Source project: CupCake."
  status: "portfolio skill; adapt and validate per project"
---

# On-Device AI & Connected Companion Devices

## Purpose
Combine a local language model, mobile UI, speech, structured emotion/action outputs, and a connected microcontroller accessory.

## Use when
Building an offline-capable Android assistant or a character/device experience that drives LEDs, motors, audio, or sensor feedback.

## Inputs
Android target, model size/quantization, device protocol, supported actions, voice requirements, and battery/performance budget.

## Workflow
1. Define the app layers: model runtime, prompt/response contract, UI, persistence, TTS, and device transport.
2. Benchmark the local model on target hardware before committing to a model size.
3. Constrain structured outputs with parsing or grammar where actions are emitted.
4. Keep conversational text separate from device commands.
5. Define a versioned BLE/WebSocket protocol with acknowledgements and timeouts.
6. Add pairing/provisioning, reconnect handling, and user-visible device state.
7. Make remote providers optional and keep offline behavior explicit.
8. Test thermal load, memory pressure, interrupted audio, reconnects, and malformed device packets.

## Deliverables
Mobile architecture, model/runtime configuration, protocol schema, interaction flow, and test plan.

## Validation
Measure tokens/sec, startup time, memory, battery impact, speech latency, and device command reliability.

## Guardrails
Never let untrusted model text directly trigger arbitrary hardware actions. Require allowlisted commands and physical safety limits.

## Source project
CupCake.
