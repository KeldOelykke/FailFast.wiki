[BooleanFalseTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/booleans/BooleanFalseTest.java):

	@Test(expected=FailFastException.class)
	public void testBooleanFalseFailNoMessage() {
		Boolean referenceA = Boolean.FALSE;
		try
		{
			if(checker.isBooleanFalse(this, referenceA))
			{
				failer.failBooleanFalse(this, "referenceA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testBooleanFalseFailMessage() {
		Boolean referenceA = Boolean.FALSE;
		try
		{
			if(checker.isBooleanFalse(this, referenceA))
			{
				failer.failBooleanFalse(this, "referenceA", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testBooleanNullNoFail() {
		Boolean referenceA = null;
		if(checker.isBooleanFalse(this, referenceA))
		{
			failer.failBooleanFalse(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testBooleanTrueNoFail() {
		Boolean referenceA = Boolean.TRUE;
		if(checker.isBooleanFalse(this, referenceA))
		{
			failer.failBooleanFalse(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}