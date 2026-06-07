<div align="center">

![issues](https://img.shields.io/github/issues/Open-GD/OpenGD?style=for-the-badge&color=blue)
![forks](https://img.shields.io/github/forks/Open-GD/OpenGD?style=for-the-badge)
![stars](https://img.shields.io/github/stars/Open-GD/OpenGD?style=for-the-badge&color=blue)
![LICENSE](https://img.shields.io/github/license/Open-GD/OpenGD?style=for-the-badge&color=blue)
<a href="https://discord.gg/gcbuuR4JWg">
<img src="https://dcbadge.vercel.app/api/server/gcbuuR4JWg">
</a>
</div>

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/Open-GD/OpenGD/releases/latest">
    <img src="https://user-images.githubusercontent.com/54410739/226145157-61edd6d9-eec4-479c-83b6-3f0c32e278c3.png" alt="Logo" width="80" height="80">
  </a>

  <h3 align="center">OpenGD - Geometry Dash Lite</h3>

  <p align="center">
    Open source implementation of Geometry Dash
    <br />   
  </p>
  
![](https://img.shields.io/badge/platforms-windows%20%7C%20linux%20%7C%20mac%20%7C%20android%20%7C%20ios-blue)
    <p align="center">
    <a href="https://github.com/Open-GD/OpenGD/issues">Report Bug</a>
    ·
    <a href="https://github.com/Open-GD/OpenGD/releases/latest">Latest Release</a>
 · 
  <a href="https://github.com/Open-GD/OpenGD/issues">Request Feature</a>
  </p>
</div>


# About This Project

This is a Geometry Dash lite implementation based on the Open-GD/OpenGD project.

## Status 

Under development. Powered by axmol (cocos2d-x 4.0 fork).

### Built With

- [axmol](https://github.com/axmolengine/axmol) - Modern fork of cocos2d-x 4.0
- C++20
- CMake

## Build Instructions

Required:
- CMake 3.20+
- C++20 Compiler (MSVC, clang, or gcc)
- axmol engine

### Quick Start (Windows)

```powershell
# Clone axmol
git clone https://github.com/axmolengine/axmol
cd axmol
./setup.ps1

# Build the project
cmake -B build_x64
cmake --build build_x64 --config RelWithDebInfo
```

## License

Distributed under the GPL v3 License. See `LICENSE` for more information.
