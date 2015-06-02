 Whenever we want to send some text message to a friend, we try to send some emotions that sounds good in expressing your feelings in such kind of icons. It’s a very interesting feature that should be include in any messaging application. Here we are going to introduce you how easily we have integrated this feature in our application.

* Creation  : Once you have created emotion icons for you application put them in them in resource folder.
* pattern Association : You can also associate some unique pattern with these icons that can be use to filter them while sending them in messages.
  All the necessary code related to this return in UiUtil.java class.
``javaMethod
static {
        for (short i = 0; i < NO_OF_EMOTICONS; i++) {
            addPattern(emoticons, emotionsPatterns[i], emotionResId[i]);
        }

    }

    public static int getEmotionId(String emotion) {
        for (short i = 0; i < NO_OF_EMOTICONS; i++) {
            String value = emotionsPatterns[i];
            if (value.equals(emotion))
                return emotionResId[i];
        }
        return emotionResId[0];
    }
    private static void addPattern(Map<Pattern, Integer> map, String smile,
            int resource) {
        map.put(Pattern.compile(Pattern.quote(smile)), resource);
    }

``javaMethodEnd

Here we are using almost 40 icons and showing them in Grids of pages and per page contains 20 icons.So you can enable popUp window using following code.So  here we have set page offset count to 2.All the code related to this is written in ChatActivity.java file.

``javaMethod
private void enablePopUpView() {
        ViewPager pager = (ViewPager) popUpView
                .findViewById(R.id.emoticons_pager);
        pager.setOffscreenPageLimit(2);
        EmoticonsPagerAdapter adapter = new EmoticonsPagerAdapter(
                ChatActivity.this, UiUtil.emotionsPatterns, this);
        pager.setAdapter(adapter);
        // Creating a pop window for emoticons keyboard
        popupWindow = new PopupWindow(popUpView, LayoutParams.MATCH_PARENT,
                (int) keyboardHeight, false);
        ImageView backSpace = (ImageView) popUpView.findViewById(R.id.back);
        backSpace.setOnClickListener(new OnClickListener() {
            @Override
            public void onClick(View v) {
                KeyEvent event = new KeyEvent(0, 0, 0, KeyEvent.KEYCODE_DEL, 0,
                        0, 0, 0, KeyEvent.KEYCODE_ENDCALL);
                messageText.dispatchKeyEvent(event);
            }
        });
        popupWindow.setOnDismissListener(new OnDismissListener() {
            @Override
            public void onDismiss() {
                emoticonsFooter.setVisibility(LinearLayout.GONE);
            }
        });
    }
``javaMethodEnd

So once icons are popUp and user select a particular icon from emotions we have to append that icon in text message as well by taking event of icon selection.

``javaMethod
@Override
    public void keyClickedIndex(final int resId, String emotion) {
        // TODO Auto-generated method stub
        ImageGetter imageGetter = new ImageGetter() {
            public Drawable getDrawable(String source) {
                Drawable d = getResources().getDrawable(resId);
                d.setBounds(0, 0, d.getIntrinsicWidth(), d.getIntrinsicHeight());
                return d;
            }
            };
        Spanned cs = Html.fromHtml("<img src ='" + resId + "'/>", imageGetter,
                null);
        currentEmo.add(emotion);
        int cursorPosition = messageText.getSelectionStart();
        messageText.getText().insert(cursorPosition, cs);
    }
``javaMethodEnd

Showing emotions in chat Messages : Once a person able to send some emotions with text message we have to render appropriate emotion with some text on chatScreen.
So we have to retrieve Spannable object and set it to TextView. All code related to this is return in UiUtil.java file.

``javaMethod
public static Spannable getSmiledText(Context context, CharSequence text) {
        Spannable spannable = spannableFactory.newSpannable(text);
        addSmiles(context, spannable);
        return spannable;
    }

    private static boolean addSmiles(Context context, Spannable spannable) {
        boolean hasChanges = false;
        for (Entry<Pattern, Integer> entry : emoticons.entrySet()) {
            Matcher matcher = entry.getKey().matcher(spannable);
            while (matcher.find()) {
                boolean set = true;
                for (ImageSpan span : spannable.getSpans(matcher.start(),
                        matcher.end(), ImageSpan.class))
                    if (spannable.getSpanStart(span) >= matcher.start()
                            && spannable.getSpanEnd(span) <= matcher.end())
                        spannable.removeSpan(span);
                    else {
                        set = false;
                        break;
                    }
                if (set) {
                    hasChanges = true;
                    spannable.setSpan(new ImageSpan(context, entry.getValue()),
                            matcher.start(), matcher.end(),
                            Spannable.SPAN_EXCLUSIVE_EXCLUSIVE);
                }
            }
        }
        return hasChanges;
    }

``javaMethodEnd