* year_review.php
* /sets/show.php
* webpack.entry.config.ts
* dashboard.entry.tsx
* ReactTarget.php
* ReactData.php


1. topic.entry.tsx (very important that it's TSX)
```
import React from 'react';

import TopicNavLinks from 'topic/components/TopicNavLinks';
import readReactTarget from 'utils/readReactTarget';
import renderReactAppToDOM from 'utils/renderReactAppToDOM';

import { hot } from 'react-hot-loader';

readReactTarget('TopicSideNav').then(({ target, data }) => {
  const HotTopicNavLinks = hot(module)(TopicNavLinks);
  renderReactAppToDOM(<HotTopicNavLinks {...data} />, target);
});
```
2. webpack.entry.config.ts
`topic: path.join(JS_DIR, 'topic', 'topic.entry'),`
3. ReactTarget
```				
<react:target
					name="TopicSideNav"
					data={$data}
					/>
```
4. `->webpackJs('topic')` in controller