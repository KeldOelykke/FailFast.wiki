[ObjectEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/ObjectEqualsTest.java):

	@Test(expected=FailFastException.class)
	public void testObjectEqualsFailNoMessage() {
		Object referenceA = null;
		Object referenceB = null;
		if(checker.isObjectEquals(this, referenceA, referenceB))
		{
			failer.failObjectEquals(this, "referenceA", "referenceB");
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectEqualsFailMessage() {
		Object referenceA = new Object();
		Object referenceB = referenceA;
		if(checker.isObjectEquals(this, referenceA, referenceB))
		{
			failer.failObjectEquals(this, "referenceA", "referenceB", "additional info");
		}
	}
	
	@Test
	public void testObjectEqualsNoFail() {
		Object referenceA = new Object();
		Object referenceB = new Object();
		if(checker.isObjectEquals(this, referenceA, referenceB))
		{
			failer.failObjectEquals(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the equals check", true);
	}