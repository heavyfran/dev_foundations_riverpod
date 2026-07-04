## Development Foundations: Core Concepts and Productivity Tools

This folder covers the core concepts and productivity tools of Dart & Flutter that you need to know to write clean, scalable code before getting started with the **Scalable Flutter App** series.

### 📑 Included Hands-on Projects (Learning Sequence)

#### 1. [Dart Data Class Generator] (data_class)
- **Topic**: Using the Dart Data Class Generator Extension
- **Content**: Learn how to efficiently manage immutable objects by automatically generating boilerplate code like `constructor`, `equatable subclass`, `copyWith`, and `toString`.

#### 2. [Callable Classes] (callable_classes)
- **Topic**: Utilizing Dart's `call()` Method
- **Content**: Learn how to call class instances like functions and practice how to leverage this in UseCase patterns to improve readability.

#### 3. [Error Handling with Either] (either_type)
- **Topic**: Functional Programming-Style Error Handling
- **Content**: Learn powerful error handling techniques that avoid try-catch statements and explicitly handle success and failure outcomes using the `Either` type from the `fpdart` package.

#### 4. [Json Serializable Primer] (json_practice)
- **Topic**: Basics of the `json_serializable` Package
- **Content**: Practice automating the process of converting complex JSON data into Dart objects and serializing them back again. (A core technology in the Clean Architecture Data Layer.)

---

## 🚀 Getting started

Each folder is a standalone project. To run a specific project, navigate to that folder and install the dependencies.

```bash
# Example: Go to the JSON practice folder
cd json_practice

# Installing dependencies
flutter pub get

# For projects that require code generation (Build Runner)
dart run build_runner build