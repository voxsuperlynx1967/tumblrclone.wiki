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


**blogs**

  * POST /api/blog - creates a blog

  * DELETE /api/images/:id - remove a blog

  * GET /api/images/:id - returns a specific blog

**tags**

  * POST /api/tag - creates a tag

  * GET /api/tag/:id - returns a specific text

**tags_posts

  ** POST /api/tag_post - creates a post tag association

  ** GET /api/tag_post - returns a post tag association

  ** DELETE /api/tag_post - returns a post tag association

