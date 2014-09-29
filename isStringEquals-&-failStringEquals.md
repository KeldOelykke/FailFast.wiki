[StringEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testStringEqualsFailNoMessage() {
		String referenceA = "";
		String referenceB = referenceA;
		try
		{
			if(checker.isStringEquals(this, referenceA, referenceB))
			{
				failer.failStringEquals(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringEqualsFailMessage() {
		String referenceA = "foo";
		String referenceB = referenceA;
		try
		{
			if(checker.isStringEquals(this, referenceA, referenceB))
			{
				failer.failStringEquals(this, "referenceA", "referenceB", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testStringEqualsNoFail() {
		String referenceA = "foo";
		String referenceB = "bar";
		if(checker.isStringEquals(this, referenceA, referenceB))
		{
			failer.failStringEquals(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
