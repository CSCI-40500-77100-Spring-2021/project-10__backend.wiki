# Meal App Complete Architecture
The following is the complete architecture for our App. We however will most likely not build all of it. Instead, will be building this out incrementally; focusing on the core features of our products first. The feature priorities are:
- [Core] Image Posting
- [Core] User Interaction (Like, Comment)
- Restaurant Integration
- Meal Recommendation
- Calorie Tracking

## Architectural Constraints
### Nonfunctional Product Characteristics
- Performance is essential for user interactions
- Cost-Effective cause we are broke
- Security
### Product Lifetime
- Evolving Architecture: As we are taking an incremental approach in building feature, the software should support the ability to add new modules easily
### Software Reuse
- Using 3rd part libraries to speed up development
- Glide for handling Android Image Handling
- Express for handling API Routing
### Number of users
- Once a social network starts growing, it tends to experience exponential growth. As such, the software should be elastic
- Software should be scalable with user growth as no one likes a slow social media
### Software Compatibility
- No plans for integrating additional software, as such, this isn't important

We have also chosen to go towards a more service-oriented architecture. As such, we'll be adding components and resources as needed during the implementation of a given feature.

## Architecture Layers
![Layered_Arch_Model](https://user-images.githubusercontent.com/32282010/111559101-4b058900-8766-11eb-8187-873d4ea85c39.jpg)
## Architecture Diagram
![Architecture](https://previews.dropbox.com/p/thumb/ABH2-sYO0jEtGDhr8WHZTLl92uN7yVZsFpm9B0y3Ee6XvTIE0uWjjqTrMCKWQ3-XZ4PwtKfI1Wm0f0YQMa55iHyGv4AE0fd1ib__uKBQOCZZmlhVa80egXUJzIIe-bF45lgGuUU3vibEVY2NsCFGQ5ogQETXl41vJcLLTwWz6RStX05nu4Zmf3MOUzoYmt2SsmhlIeoWp691aCxOfrk8ZHssPPEkF5PTLNGUnt3hdBA_DRA2e5DwutkuCX4m1FMNjTjha-PEUGUZjAEcpuz6w7935s0h48MRjji2u5ukKHgCgO9fFi-Wqi_CjKIgzqK7FR9qryJHFjvwbG-Bn1BdB_wVKMpzlr4cIEAoKnVG2qHZVQ/p.png?fv_content=true&size_mode=5)
