![image](https://user-images.githubusercontent.com/30558501/178810832-5c5b6ab5-8bce-4af2-8af4-6c2c13a4da29.png)
**Code:**

`> <!-- Task VCreate Page Header -->`
`> <div class="navbar navbar-expand-lg navbar-light bg-light">`
`>     <div class="container-fluid">`
`>         <div class="navbar-brand text-truncate col-6 col-md-9 pl-0">`
`>             <span class="text-secondary"><i class="fa fa-tasks"></i>&nbsp;<?php echo $displayName; ?></span>`
`>             <?php echo CHtml::encode($model->name); ?>`
`>         </div>`
`>         <div class="form-inline">`
`>             <a class="btn btn-outline-secondary btn-sm mr-1" href="javascript:void(0);" onclick="history.go(-1)"><?php echo Yii::t('app', 'Cancel'); ?></a>`
`>             <?php`
`>             echo CHtml::htmlButton(`
`>                 $actionModel->isNewRecord ? Yii::t('app', 'Save') : Yii::t('app', 'Save'),`
`>                 array(`
`>                     'type' => 'submit',`
`>                     'class' => 'btn btn-success btn-sm px-3',`
`>                     'id' => 'save-button1',`
`>                     'name' => 'submit'`
`>                 )`
`>             );`
`>             ?>`
`>         </div>`
`>     </div>`
`> </div>`
`> <!-- Task VCreate Page Body -->`



test