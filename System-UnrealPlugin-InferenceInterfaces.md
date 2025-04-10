# Inference Interfaces

The `UInferenceInterface` class defines the core interface used for embedding machine learning models into our framework. This base class provides a simple contract for loading a model and running inference, and is meant to be extended with backend-specific implementations such as ONNX.

---

## Overview

`UInferenceInterface` serves as an abstraction layer between Unreal Engine and the specific runtime used to evaluate machine learning models. It is designed to:
- Standardize model input/output interaction
- Allow swappable backend implementations (ONNX, Torch, custom C++ inference, etc.)
- Expose key inference operations to Blueprints

---

## Usage

You should never use `UInferenceInterface` directly. Instead, create a subclass that implements the following two key methods:

---

## Key Methods

### virtual bool LoadModel(const FString& ModelPath)
Attempts to load a machine learning model from a given file path. Should return `true` if the model is loaded successfully.

- The base implementation does nothing and always returns `false`.
- Override this in your implementation to prepare any model runtime/session (e.g., ONNX SessionPtr).

### virtual FString RunInference(const TArray<float>& Observation)
Runs the model using the provided input observation array.

- Should return a comma-separated string representing the output actions (e.g., "0.1,1.0,0.0").
- Override this in your implementation to perform tensor creation, model execution, and output formatting.

---

## Blueprint Exposure

Both `LoadModel` and `RunInference` are marked `BlueprintCallable`, allowing you to:
- Load models and run inference logic from within Unreal Blueprints
- Chain logic in `BeginPlay`, `Tick`, or other Blueprint events

This makes it possible to test and deploy models without writing custom C++ for simple use cases.

---

## Subclass Responsibilities

Any implementation of `UInferenceInterface` must:
1. Define `LoadModel()` and `RunInference()`
2. Manage internal runtime state (e.g., session pointers, runtime handles)
3. Validate input sizes, formats, and output parsing


