Create a file named `MyPanel.php`

```PHP
<?php

/**
 * MyPanel class
 *
 */
class MyPanel extends TPanel {

    /**
     * @return string tag name of the button
     */
    protected function getTagName() {
        return strtolower($this->getPanelTag());
    }

    /**
     * @return MyTPanelTag the tag name of the button. Defaults to MyPanelTag::Div.
     */
    public function getPanelTag() {
        return $this->getViewState('PanelTag', MyPanelTag::Div);
    }

    /**
     * @param MyPanelTag the tag name of the button.
     */
    public function setPanelTag($value) {
        $this->setViewState('PanelTag', TPropertyValue::ensureEnum($value, 'MyPanelTag'), MyPanelTag::Div);
    }

}

/**
 * MyPanelTag class.
 * MyPanelTag defines the enumerable type for the possible tag names that a {@link MyPanel} can use for rendering.
 *
 * The following enumerable values are defined:
 * - Div: a div tag is rendered
 * - Section: a section tag is rendered
 * - Article: a article tag is rendered
 * - Footer: a footer tag is rendered
 */
class MyPanelTag extends TEnumerable {

    const Div = 'Div';
    const Section = 'Section';
    const Article = 'Article';
    const Footer = 'Footer';

}

```

Usage
```HTML
<com:MyPanel PanelTag="Section">
 ... Some content ...
</com:MyPanel>
```

will display
```HTML
<section>
 ... Some content
</section>
```