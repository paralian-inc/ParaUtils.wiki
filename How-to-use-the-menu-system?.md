# How to use the menu system?

Here below is an example class on how to use the regular Menu system.

    public class PlayerInteractionMenu extends Menu {
    
        public PlayerInteractionMenu(PlayerUtilManager playerMenuUtility) {
            super(playerMenuUtility);
        }
    
        @Override
        public String getMenuName() {
            return common.color("&aDemo Menu");
        }
    
        @Override
        public int getSlots() {
            return 27;
        }
    
        @Override
        public void handleMenu(InventoryClickEvent e) {
            p = (Player) e.getWhoClicked();
            switch(e.getCurrentItem().getType()){
                case SUNFLOWER:
                    if(e.getCurrentItem().getItemMeta().getDisplayName().equalsIgnoreCase("Demo Item")){
                        p.sendMessage("You can do anything you would do regularly");
                        p.closeInventory();
                        break;
                    }
            }
    
        }
    
        @Override
        public void setMenuItems() {
            setFillerGlass();
    
            ItemStack sunFlower = new ItemStack(Material.SUNFLOWER, 1);
            ItemMeta sunFlowerMeta = sunFlower.getItemMeta();
    
            sunFlowerMeta.setDisplayName("Demo Item");
            ArrayList<String> sunFlowerLores = new ArrayList<>();
    
            sunFlowerLores.add("This is a demo item");
    
            sunFlowerMeta.setLore(sunFlowerLores);
            sunFlower.setItemMeta(sunFlowerMeta);
    
            inv.setItem(13, sunFlower);
        }
    }
