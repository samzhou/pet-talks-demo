# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a WeChat Mini Program TypeScript template for "爪爪AI小程序DEMO" (PawAI Mini Program Demo) - a pet management application. The project uses TypeScript with strict compiler settings and targets WeChat's Mini Program platform.

## Architecture

### Directory Structure
- `miniprogram/` - Main application source code (root directory for WeChat Mini Program)
  - `app.ts` - Application entry point with global configuration
  - `app.json` - Application configuration (pages, window settings, component framework)
  - `pages/` - Application pages (index, logs)
  - `utils/` - Utility functions
- `typings/` - TypeScript type definitions for WeChat Mini Program APIs
- `project.config.json` - WeChat Developer Tools configuration
- `tsconfig.json` - TypeScript compiler configuration

### WeChat Mini Program Specifics
- Uses Component-based architecture (pages are defined as Components)
- Glass-easel component framework enabled
- Skyline rendering enabled for better performance
- TypeScript compiler plugin enabled in WeChat Developer Tools
- App ID: `wx1c7441c6053721bb`

### Key Configuration
- TypeScript target: ES2020
- Strict mode enabled with comprehensive type checking
- Custom type definitions located in `./typings`
- Tab size: 2 spaces
- Component framework: glass-easel
- Lazy code loading: requiredComponents

## Development Commands

This project doesn't define npm scripts in package.json. Development is handled through WeChat Developer Tools:

- **Preview/Debug**: Use WeChat Developer Tools to open the project and preview in simulator
- **Build**: WeChat Developer Tools handles compilation automatically
- **Deploy**: Use WeChat Developer Tools to upload to WeChat servers

## TypeScript Configuration

The project uses strict TypeScript settings:
- `strictNullChecks`, `noImplicitAny`, `strict` enabled
- Experimental decorators enabled for WeChat Mini Program APIs
- Custom type roots pointing to `./typings` for WeChat API definitions

## Product Features (from 产品功能说明.md)

The application is designed as a comprehensive pet management system including:
- Pet profile management (name, avatar, breed, personality)
- Pet consultation system with AI recommendations
- Mood recording for pets
- Pet member management with role-based permissions (owner, family, friend)
- Achievement/badge system for user engagement
- Personal profile management

Mock data is required for all features to facilitate backend integration.

## WeChat Mini Program Development Notes

- Use `wx.*` APIs for WeChat-specific functionality (storage, login, navigation)
- Pages are registered in `app.json` pages array
- Use `.wxml` for templates, `.wxss` for styles, `.ts` for logic, `.json` for page config
- Component data binding uses `this.setData()` method
- Navigation between pages uses `wx.navigateTo()`