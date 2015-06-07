[From ObjectIsNotNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/ObjectNullTest.java):


	private ICallContractor contractor;
	private IChecker checker;
	private IFailer failer;

	/**
	 * @throws java.lang.Exception
	 */
	@Before
	public void setUp() throws Exception {
		// this trinity would be in you application startup section
		ICallContractor callContractor = new CallContractor();
		IChecker checker = new Checker(callContractor);
		IFailer failer = new Failer(callContractor);
		// easiest if you have access to each of the 3 from your code
		this.contractor = callContractor;
		this.checker = checker;
		this.failer = failer;
		// if you want 1 instance grouping the trinity
		IFailFast failFastOrNull = new FailFast(checker, failer, callContractor);
		// if you want static access to the trinity
		SFailFast.setFailFastOrNull(failFastOrNull);
	}

	/**
	 * @throws java.lang.Exception
	 */
	@After
	public void tearDown() throws Exception {
		// this would be in you application shutdown section
		SFailFast.setFailFastOrNull(null);
		this.checker = null;
		this.failer = null;
		this.contractor = null;
	}
