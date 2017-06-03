for the bone axe, it doesn't seem that it has been given a toolclass string such as this defined in it's class constructor: 
this.setHarvestLevel("axe", material.getHarvestLevel());

If you oredict your lit fabric torch as "torch", it should automatically be accepted for re-lighting primal torches/lanters, etc

If you oredict your bone blade as "toolWorkBlade" it will automatically pick up all the workblade recipes, 

It will need a container item defined in the item class, so that it takes damage and stays in the grid rather than being consumed:

    @Override
    public boolean hasContainerItem(ItemStack stack)
    {
        return stack.getItemDamage() < this.getMaxDamage(stack);
    }

    @Override
    public ItemStack getContainerItem(ItemStack stack)
    {
        ItemStack container = stack.copy();
        container.attemptDamageItem(1, CommonUtils.random);
        return container;
    }