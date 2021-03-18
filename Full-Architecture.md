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
![Architecture](https://lh3.googleusercontent.com/OZWFSfvRKy7XugpEmvXlEYqOpUfnZ5Vf8EJz3HlVN0VN1Mfiv7L1-Xlkzp2dILNwrijyBDVVv45oWw=w2048-h1219-rw)
