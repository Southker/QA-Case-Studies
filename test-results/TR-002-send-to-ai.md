# TR-002: Send a saved post to AI to generate a caption

**Module:** Posts / AI captioning;
**Type:** Functional, positive test;
**Priority:** High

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
- The AI failed to generate a caption when a link was added.
- Analysis in Make.com showed that the link had been embedded in the
  filename. This broke the workflow, which terminated automatically
  with no error message.

## Impact
Users cannot generate a caption for a post that includes a link, so no
AI draft is produced for it. Because no error message appears, they may
not know the process failed or why, and may keep waiting or retrying.

## Suggested fix
- Keep the link in its own field and do not use it to build the
  filename.
- Sanitise filenames before passing them to Make.com.
- Show the user an error if caption generation fails.

## Test result
- Failed

## Severity 
- High
