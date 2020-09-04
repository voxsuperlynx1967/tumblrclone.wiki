# HTML

  * GET / StaticPagesController#root

# API Endpoints

**users**
 
  * POST / signup

  
**session**

  * GET / getcurrentUser

  * PUT / login

  * DELETE / logout


**posts**

  * GET /api/posts - returns relevant (or random, at least) posts (hopefully filtered by data/params)

  * GET /api/posts/:id - returns a specific post

  * POST /api/posts - creates a post

  * PATCH /api/posts/:id - edit a post

  * DELETE /api/posts/:id - remove a post


** images (as in an image entity belonging to a post)

  * POST /api/images - creates an image
  * DELETE /api/images/:id - remove an image
  * GET /api/images/:id - returns a specific image

** texts (as in a text entity belonging to a post)

  * POST /api/texts - creates a text
  * DELETE /api/texts/:id - remove a text
  * GET /api/texts/:id - returns a specific text

