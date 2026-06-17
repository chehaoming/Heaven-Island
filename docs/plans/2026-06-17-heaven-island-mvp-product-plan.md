# Heaven Island MVP Product Plan

## 1. Product Positioning

Heaven Island is a private digital memorial space for people and pets. The first version should focus on helping users create a quiet, personal place to store photos, videos, and written memories of someone or a pet they still love.

The product should not position itself as a tool to "bring back" the deceased in the first version. AI should be framed as a memory-writing assistant, not as a personality recreation engine.

Recommended positioning:

> A private memorial island for someone you loved, or a pet who loved you back.

Supporting message:

> Keep their photos, videos, and stories in one quiet place.

The product's first trust promise:

> Your memorial island is private by default. Only you can see it unless you choose otherwise.

## 2. Target Market

The first launch should target overseas users, especially English-speaking markets such as the United States, Canada, the United Kingdom, Australia, and New Zealand.

The initial market is not mass-market social networking. The target is a small group of high-intent users who are willing to create a memorial space for:

- A deceased parent, partner, grandparent, child, friend, or other loved one.
- A deceased pet, especially dogs and cats.

The first version should support both human and pet memorials, but the entry point should split the experience clearly.

First screen:

> Who would you like to remember?

Options:

- Someone I loved
- A beloved pet

This avoids using cold labels like "it" for pets and keeps the tone emotionally respectful.

## 3. MVP Goal

The MVP's purpose is to validate whether users are willing to:

1. Create a private memorial island.
2. Upload real photos or videos.
3. Add personal memory text.
4. Save an AI-assisted memorial introduction.
5. Return later to view or add more memories.

The MVP should not optimize for DAU. This product is naturally low-frequency but high-emotion. The first validation should focus on trust, completion, upload behavior, and retention around memory moments.

Primary validation question:

> Will users trust a new product enough to store meaningful memories of a deceased loved one or pet?

## 4. MVP Scope

### Must Have

- Mobile-first Web App.
- PWA support.
- Android shell using Capacitor, TWA, or WebView.
- Email login or passwordless login.
- Create one private memorial island.
- Choose memorial type: person or pet.
- Add basic profile fields.
- Upload limited photos and videos.
- Display a private memorial homepage.
- AI-generated memorial introduction based on user-provided text.
- User can edit and save AI-generated text.
- Basic usage limits.
- Delete memorial island and account data.
- Simple landing page for X and Instagram traffic.

### Should Have

- Photo grid.
- Video playback.
- Memory timeline.
- Anniversary or memorial date display.
- Basic analytics for funnel tracking.
- Waitlist or feedback form.

### Not in MVP

- Public memorial pages.
- Family or friend invitations.
- Collaborative uploads.
- Comments from other users.
- Virtual flower marketplace.
- AI chat with the deceased.
- AI personality recreation.
- Voice cloning.
- Deep video understanding.
- Native Android-only features.
- Complex subscription billing.

## 5. User Flow

### First-Time Flow

1. User lands from X or Instagram.
2. User sees a simple product promise and opens the app.
3. User chooses:
   - Someone I loved
   - A beloved pet
4. User creates an account.
5. User fills in basic details.
6. User uploads 3-10 photos or one short video.
7. User writes a few lines about the person or pet.
8. AI generates a gentle memorial introduction.
9. User edits and confirms the text.
10. App creates the private memorial island.
11. User can continue adding memories.

### Returning Flow

1. User opens the memorial island.
2. User views photos, videos, and the memorial introduction.
3. User adds a new memory.
4. User may regenerate or edit the memorial text.
5. User may see future locked options, such as more storage or memorial video generation.

## 6. Memorial Island Structure

The core product object should be `MemorialIsland`.

Shared fields:

- `id`
- `ownerUserId`
- `type`: `person` or `pet`
- `name`
- `avatarMediaId`
- `birthDate`
- `passingDate`
- `shortBio`
- `aiIntroduction`
- `privacy`: default `private`
- `createdAt`
- `updatedAt`

Person-specific fields:

- `relationship`
- `pronouns`, optional
- `lifeKeywords`, optional

Pet-specific fields:

- `petType`
- `breed`, optional
- `adoptionDate`, optional
- `favoriteThings`, optional

Related objects:

- `MediaAsset`: photos and videos.
- `MemoryEntry`: user-written memories.
- `AiGeneration`: generated text history and usage count.
- `UsageLimit`: per-user and per-island limits.

## 7. First-Version Limits

To control server and storage costs, the free MVP should include strict limits:

- One account can create one memorial island.
- One island can upload up to 30 photos.
- One island can upload up to 1-3 short videos.
- Video length limit: 30-60 seconds.
- File size limit before upload.
- Images are compressed after upload.
- Original full-resolution files do not need to be preserved in MVP.
- AI generation limit: 1-3 generations per island per day.

These limits should be presented gently as product boundaries, not as aggressive monetization.

Example copy:

> The early version supports one private island with a small set of meaningful memories.

## 8. AI Scope

The first version should use AI only for text assistance.

Allowed AI features:

- Generate memorial introduction.
- Rewrite user memories in a warmer tone.
- Suggest photo captions.
- Generate a short tribute message.

Avoid in MVP:

- Simulating the deceased person's personality.
- Speaking as the deceased person without clear framing.
- Voice cloning.
- Chatbot conversations.
- "Resurrection" language.

AI tone requirements:

- Gentle.
- Respectful.
- Non-religious by default.
- Editable by the user.
- Clearly framed as AI-assisted writing.

Example AI prompt direction:

> Write a warm, respectful memorial introduction based on the user's notes. Do not pretend to be the deceased. Do not make up specific facts. Keep the tone gentle and private.

## 9. Privacy and Trust

Default privacy must be private.

MVP privacy model:

- Only the owner can see the memorial island.
- No public pages.
- No automatic sharing.
- No search indexing.
- No social feed.
- User can delete media, memorial island, and account.

Trust features to include early:

- Clear private-by-default message.
- Simple privacy policy.
- Simple data deletion flow.
- Clear AI disclosure.
- No use of uploaded memories for public examples.
- No fake user stories in marketing.

Future privacy levels:

- Invited family and friends.
- Private share link.
- Public memorial page.

These should not be included in MVP unless validation demands them.

## 10. Technical Architecture

Recommended first-version stack:

- Frontend: Next.js or React mobile-first Web App.
- App shell: Capacitor, TWA, or WebView for Android.
- Backend: Supabase or similar BaaS.
- Auth: Supabase Auth, email/password, magic link, or Google login.
- Database: Postgres.
- Storage: Supabase Storage, Cloudflare R2, or S3-compatible storage.
- AI: OpenAI, Gemini, or another text-generation provider.
- Analytics: PostHog, Plausible, or a simple event table.
- Error monitoring: Sentry or equivalent.

Recommended approach:

Start with Web/PWA first, then package Android once the core flow works.

Avoid:

- Building full native Android first.
- Building custom media infrastructure too early.
- Adding complex payment before demand is validated.
- Doing heavy AI analysis on every uploaded image or video.

## 11. Key Pages

### Landing Page

Purpose:

- Convert X and Instagram traffic.
- Explain the product in one screen.
- Let users join or start creating.

Core sections:

- Product promise.
- Person/pet use case.
- Private-by-default trust message.
- Early access or start button.

### Onboarding

Purpose:

- Let the user choose memorial type.
- Keep the first action emotionally simple.

Main screen:

> Who would you like to remember?

Options:

- Someone I loved
- A beloved pet

### Create Island

Purpose:

- Collect only enough information to generate the first memorial page.

Person fields:

- Name
- Relationship
- Birthday, optional
- Date of passing, optional
- A few words about them

Pet fields:

- Name
- Pet type
- Birthday or adoption day, optional
- Date of passing, optional
- Favorite things

### Upload Memories

Purpose:

- Encourage the user to add a small number of meaningful photos or videos.

Recommended prompt:

> Add a few memories to begin their island.

### AI Tribute Draft

Purpose:

- Give the user a fast sense of completion.
- Let the user edit before saving.

### Memorial Island Home

Purpose:

- Become the emotional center of the product.

Sections:

- Cover photo or avatar.
- Name and dates.
- Memorial introduction.
- Photo/video grid.
- Memories.
- Add memory button.

## 12. Growth Strategy

The first growth channel should be organic content on X and Instagram.

Content strategy:

- Gentle short posts.
- Pet loss reflection posts.
- Digital memorial education.
- Product-building-in-public updates.
- Soft landing page calls to action.

Recommended content themes:

- "A private place for the photos you cannot delete."
- "For the pet who was there through everything."
- "Some memories deserve more than a folder."
- "A quiet island for someone you still love."
- "Digital memorials should feel private, not public."

Automation can help with:

- Drafting post ideas.
- Scheduling content.
- Rewriting high-performing posts.
- Tracking engagement and signups.
- Creating simple image templates.

Automation should not be used for:

- Mass direct messages.
- Auto-commenting on grief posts.
- Scraping bereaved users.
- Using real tragedies for engagement.
- Fake testimonials.

## 13. Validation Metrics

Top-of-funnel:

- Landing page visits.
- Start button click rate.
- Signup conversion rate.

Activation:

- Memorial type selection rate.
- Create island completion rate.
- Percentage of users uploading 3+ photos.
- Percentage of users writing memory text.
- AI draft save rate.

Engagement:

- Day 1 return rate.
- Day 7 return rate.
- Additional memory added after first session.
- Time spent on memorial island page.

Trust:

- Data deletion requests.
- Upload abandonment rate.
- Privacy page clicks.
- User feedback sentiment.

Future monetization signals:

- Clicks on "more storage".
- Clicks on "generate memorial video".
- Clicks on "permanent memorial island".
- Users reaching upload limits.

## 14. Future Monetization

The MVP should be free, but future paid boundaries should be designed from the beginning.

Potential paid offerings:

- More storage.
- Multiple memorial islands.
- Long video upload.
- Original quality backup.
- AI memorial video generation.
- Premium themes.
- Permanent memorial island.
- Private family sharing.
- Digital flowers, candles, and tribute gifts.

Recommended future pricing experiments:

- Monthly plan: $4.99-$9.99.
- Annual plan: $39-$79.
- Permanent memorial island: $49-$199.
- AI memorial video: $4.99-$29.99 per generation.
- Digital tribute gifts: $1.99-$19.99.

Important:

The product should not threaten users with losing memories if they stop paying. Paid plans should unlock capacity, polish, and long-term guarantees, not create emotional pressure.

## 15. Risks

### Trust Risk

Users may hesitate to upload deeply personal memories to a new brand.

Mitigation:

- Private-by-default.
- Simple deletion controls.
- Clear data policy.
- No public sharing in MVP.

### Ethical Risk

AI may feel like it is exploiting grief.

Mitigation:

- Avoid resurrection language.
- Keep AI as writing assistance.
- Do not simulate the deceased.
- User must approve all generated text.

### Cost Risk

Photo and video storage may become expensive.

Mitigation:

- Strict upload limits.
- Compress media.
- Limit video length.
- Avoid full-resolution storage in MVP.

### Growth Risk

The product may be too sensitive for aggressive marketing.

Mitigation:

- Use soft content.
- Avoid tragedy-driven growth.
- Focus on pet memorial and private memory themes.

## 16. Suggested MVP Build Order

1. Landing page.
2. Auth.
3. Create memorial island flow.
4. Media upload with strict limits.
5. Memorial island home page.
6. AI tribute generation.
7. Edit and save AI text.
8. Basic analytics.
9. Deletion and privacy flows.
10. PWA polish.
11. Android wrapper.

## 17. First Milestone Definition

The first useful milestone is not a full app store launch. It is a working private beta where a real user can:

1. Open a mobile web link.
2. Create an account.
3. Choose person or pet.
4. Create one memorial island.
5. Upload photos or a short video.
6. Generate and edit a memorial introduction.
7. Reopen the island later.

If 20-50 real users complete this flow and several voluntarily upload meaningful memories, the idea has early validation.

