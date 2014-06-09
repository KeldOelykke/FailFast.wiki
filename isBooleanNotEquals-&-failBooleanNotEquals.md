[BooleanNotEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/booleans/BooleanNotEqualsTest.java):

	@Test(expected=FailFastException.class)
	public void testBooleanNotEqualsFailNoMessage() {
		Boolean referenceA = Boolean.FALSE;
		Boolean referenceB = Boolean.TRUE;
		try
		{
			if(checker.isBooleanNotEquals(this, referenceA, referenceB))
			{
				failer.failBooleanNotEquals(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testBooleanNotEqualsFailMessage() {
		Boolean referenceA = Boolean.TRUE;
		Boolean referenceB = Boolean.FALSE;
		try
		{
			if(checker.isBooleanNotEquals(this, referenceA, referenceB))
			{
				failer.failBooleanNotEquals(this, "referenceA", "referenceB", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testBooleanNotEqualsNoFail() {
		Boolean referenceA = Boolean.TRUE;
		Boolean referenceB = referenceA;
		if(checker.isBooleanNotEquals(this, referenceA, referenceB))
		{
			failer.failBooleanNotEquals(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the not-equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}