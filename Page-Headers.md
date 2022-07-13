![image](https://user-images.githubusercontent.com/30558501/178810832-5c5b6ab5-8bce-4af2-8af4-6c2c13a4da29.png)

**Code:**
```php
<!-- Task VCreate Page Header -->
<div class="navbar navbar-expand-lg navbar-light bg-light">
    <div class="container-fluid">
        <div class="navbar-brand text-truncate col-6 col-md-9 pl-0">
            <span class="text-secondary"><i class="fa fa-tasks"></i>&nbsp;<?php echo $displayName; ?></span>
            <?php echo CHtml::encode($model->name); ?>
        </div>
        <div class="form-inline">
            <a class="btn btn-outline-secondary btn-sm mr-1" href="javascript:void(0);" onclick="history.go(-1)"><?php echo Yii::t('app', 'Cancel'); ?></a>
            <?php
            echo CHtml::htmlButton(
                $actionModel->isNewRecord ? Yii::t('app', 'Save') : Yii::t('app', 'Save'),
                array(
                    'type' => 'submit',
                    'class' => 'btn btn-success btn-sm px-3',
                    'id' => 'save-button1',
                    'name' => 'submit'
                )
            );
            ?>
        </div>
    </div>
</div>
<!-- Task VCreate Page Body -->
```

**Description:**
![image](https://user-images.githubusercontent.com/30558501/178815133-6cc4ca9d-26da-4780-8b78-aab7d4a09f94.png)

We have added a navbar class from bootstrap as follows:
1. Here you can set the icon and the Title. See 3, 4, and 5 in the screenshot above. Also, here for the mobile feature you need to truncate the title. E.g. `text-truncate col-6 col-md-9`
2. In this section (`form-inline`), you can add the buttons which will be aligned to the right. See 6, and 7 in the screenshot above.

**Result:**
![image](https://user-images.githubusercontent.com/30558501/178816467-cb01cb56-a454-4326-847e-88882e0fbb07.png)

_**Notes:**_
> * Use `btn-sm` in the headers.
> * You can adjust the button with `px-3` in order to lengthen the button.