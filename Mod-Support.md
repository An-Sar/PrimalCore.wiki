For custom axes, to ensure that the tool will be able to harvest logs make sure to define the toolClass string of "axe" in the class constructor: 

    public CustomAxe(Item.ToolMaterial material)
    {
        this.setHarvestLevel("axe", material.getHarvestLevel());
    }

If you oredict your lit custom torches as "torch", it should automatically be accepted for re-lighting primal torches/lanterns, etc

If you oredict custom blades or knifes that you wish function similar to work blades as "toolWorkBlade" it will automatically pick up all the recipes. The custom blade will need a container item defined in the item class, so that it takes damage and stays in the grid rather than being consumed:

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