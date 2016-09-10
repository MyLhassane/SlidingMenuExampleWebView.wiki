`public class Fragment1 extends Fragment {`
    `public Fragment1() {`
    `}`


    `@Override`
    `public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {`
        `View rootView = inflater.inflate(R.layout.fragment1, container, false);`

        `// WebView`

        `WebView webView = (WebView)rootView.findViewById(R.id.webView);`
        `webView.loadUrl("file:///android_asset/html/index.html");`

        `return rootView;`

    `}`
`}`