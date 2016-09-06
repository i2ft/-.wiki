소프트웨어 디자인 패턴중 하나

 -사용자는 복잡한 내부절차를 알지 못해도 단순한 인퍼페이스로 시스템을 사용이 가능하다.

    /* Complex parts */
    
    class CPU {
    	public void freeze() { ... }
  	public void jump(long position) { ... }
	public void execute() { ... }
    }

    class Memory {
	public void load(long position, byte[] data) {
		...
	    }
    }

    class HardDrive {
	public byte[] read(long lba, int size) {
		...
	    }
    }

    /* Façade */

    class Computer {
	public void startComputer() {
                CPU cpu = new CPU();
                Memory memory = new Memory();
                HardDrive hardDrive = new HardDreive();
		cpu.freeze();
		memory.load(BOOT_ADDRESS, hardDrive.read(BOOT_SECTOR, SECTOR_SIZE));
		cpu.jump(BOOT_ADDRESS);
		cpu.execute();
	    }
    }

    /* Client */

    class You {
	public static void main(String[] args) throws ParseException {
		Computer facade = /* grab a facade instance */;
		facade.startComputer();
	    }
    }