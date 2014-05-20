[ObjectNotEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/ObjectNotEqualsTest.java):

	@Test(expected=FailFastException.class)
	public void testObjectNotEqualsFailNoMessage() {
		Object referenceA = null;
		Object referenceB = new Object();
		if(checker.isObjectNotEquals(this, referenceA, referenceB))
		{
			failer.failObjectNotEquals(this, "referenceA", "referenceB");
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectNotEqualsFailMessage() {
		Object referenceA = new Object();
		Object referenceB = new Object();
		if(checker.isObjectNotEquals(this, referenceA, referenceB))
		{
			failer.failObjectNotEquals(this, "referenceA", "referenceB", "additional info");
		}
	}
	
	@Test
	public void testObjectNotEqualsNoFail() {
		Object referenceA = new Object();
		Object referenceB = referenceA;
		if(checker.isObjectNotEquals(this, referenceA, referenceB))
		{
			failer.failObjectNotEquals(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the not-equals check", true);
	}