# TC-002: Send a saved post to AI to generate a caption

**Module:** Posts / AI captioning;
**Type:** Functional, positive test;
**Priority:** High;

## Objective
Verify that sending a saved post to AI creates a draft with a caption
that suits the image.

## Preconditions
- The user has a registered account with access to the AI feature
- A valid image file is ready to upload

## Test data
- Image: any image with alowed extensions. 
- Link: `https://demo.test`

## Steps
1. Log in to the application.
2. Click **Single post**.
3. Upload an image.
4. Enter `https://demo.test` in the link field and click **Save**.
5. Go to **Saved posts**.
6. Select the checkbox beside the saved post.
7. Click **Send to AI**.
8. Once processing finishes, open **Drafts**.

## Expected result
- The AI analyses the image and writes a relevant caption.
- The post is saved in Drafts with the same image, link and the new
  caption.

## Actual result
- 
