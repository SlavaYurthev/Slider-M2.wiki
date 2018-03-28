## Slider extension

Magento 2.x version compatible

### Instalation

* Download or Install Extension from here or Magento Marketplace
* If you download archive and don't use composer, you must put extension to magento_dir/app/code/SY/Slider dir
* Run upgrade mode
* Enjoy

### Features

* Upload Images
* Rotate Images

### Insert

Use Magento Widgets. Select "Slider" Widget And Set Him.

### CMS Insert

`{{block class="SY\\Slider\\Block\\Slider"}}`

**Custom Filtering:** `ids="your_item_ids"` by commas separated

### XML Insert

`<block class="SY\Slider\Block\Slider" />`

**Custom Filtering:**

```
<arguments>
	<argument name="ids" xsi:type="array">
		<item name="0" xsi:type="string">your_item_id</item>
		<item name="1" xsi:type="string">your_item_id</item>
	</argument>
</arguments>
```

### Composer Installation via github

`composer config repositories.sy-slider vcs git@github.com:SlavaYurthev/Slider-M2.git`

`composer require sy/slider`

`php bin/magento module:enable SY_Slider`

`php bin/magento setup:upgrade`

### JS Libraries Info

* jQuery
* bxSlider

### Release

* Current version 0.3.0